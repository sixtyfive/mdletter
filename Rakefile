require 'date'
require 'pathname'
require 'yaml'

SHARED_TEMPLATES = File.join(__dir__, 'templates')
SHARED_RES = File.expand_path('../res', __dir__)
SHARED_PLACEHOLDERS = File.join(SHARED_RES, 'placeholders.yml')
PLACEHOLDER = /\{[A-Z][A-Z_]*\}/
FILLER_WORDS = %w[der die das des dem den ein eine einer eines und von vom the a an of and]
CV_NAMES = %w[lebenslauf cv resume curriculum-vitae]
GERMAN_MONTHS = %w[Januar Februar März April Mai Juni Juli August September Oktober November Dezember]

def sensible_browser_binary
  binary_names = %w[google-chrome google-chrome-stable chromium chromium-browser google-chrome-beta google-chrome-dev]
  paths = ENV['PATH'].split(File::PATH_SEPARATOR)
  candidates = binary_names.flat_map { |name| paths.map { |path| File.join(path, name) } }
  candidates.find { |f| File.file?(f) && File.executable?(f) } or
    raise 'No usable Chrome-ish binary found. Please install Chromium or Google Chrome!'
end

# The document's own templates win over the ones shipped with mdletter.
def template_for(name)
  shared = Pathname.new(SHARED_TEMPLATES).relative_path_from(Pathname.pwd).to_s
  ['templates', shared].each do |templates|
    dir = File.join(templates, name)
    layout = File.join(dir, 'layout.html')
    if File.exist?(layout)
      css = %w[screen.css mobile.css print.css].map { |f| File.join(dir, f) }.select { |f| File.exist?(f) }
      return [css, layout]
    end

    layout = File.join(templates, "#{name}.template.html")
    if File.exist?(layout)
      css = ['font-faces.css', "#{name}.css"].map { |f| File.join(templates, f) }.select { |f| File.exist?(f) }
      return [css, layout]
    end
  end

  raise "Missing template ('#{name}/layout.html' or '#{name}.template.html' in './templates/' or '#{SHARED_TEMPLATES}/') for input file '#{name}.md'!"
end

# A plain cv.md may have a cv-de.md or cv-en.md symlink that tells its language.
def template_name_for(md)
  name = File.basename(md, '.md')
  return name unless name == 'cv'

  link = %w[cv-de.md cv-en.md].find { |f| File.symlink?(f) && File.readlink(f) == md }
  link ? File.basename(link, '.md') : name
end

def front_matter_of(text)
  text[/\A---\n.*?^---$/m].to_s
end

# "de" or "en": from the file's name (cv-de.md) or else its front matter's `lang`.
def language_of(md, text)
  template_name_for(md)[/-(de|en)\z/, 1] || front_matter_of(text)[/^lang: *['"]?(de|en)/, 1] || 'de'
end

def date_in(language, date)
  return date.strftime('%-d %B %Y') if language == 'en'

  "#{date.day}. #{GERMAN_MONTHS[date.month - 1]} #{date.year}"
end

# A value as it is printed; nil if it is not set.
def printed_value(name, value, language)
  return date_in(language, value) if value.is_a?(Date)
  return if value.to_s.strip.empty?
  return value.to_s unless name == 'SALARY_EXPECTATION' && value.is_a?(Integer)

  grouped = value.to_s.gsub(/(?<=\d)(?=(\d{3})+\z)/, language == 'en' ? ',' : '.')
  language == 'en' ? "€#{grouped} gross per year" : "#{grouped} € brutto im Jahr"
end

# What placeholders stand for: {DATE} is today; the others are set in
# res/placeholders.yml or, for one document, under `placeholders` in its front matter.
def placeholder_values(front_matter, language)
  shared = File.exist?(SHARED_PLACEHOLDERS) ? YAML.safe_load_file(SHARED_PLACEHOLDERS, permitted_classes: [Date]) : nil
  own = (YAML.safe_load(front_matter, permitted_classes: [Date]) || {})['placeholders']
  [shared, own].each_with_object('DATE' => date_in(language, Date.today)) do |values, all|
    (values || {}).each do |name, value|
      printed = printed_value(name, value, language)
      all[name] = printed if printed
    end
  end
end

# The Markdown with its placeholders replaced. Those without a value are kept, but
# quoted in the front matter, where YAML would take the braces for a mapping.
def source_of(md)
  text = File.read(md, encoding: 'UTF-8')
  front_matter = front_matter_of(text)
  quoted = front_matter.gsub(/^( *- |[\w-]+: +)([^'"\n].*)$/) do
    key, value = $1, $2
    value.match?(PLACEHOLDER) ? "#{key}'#{value.gsub("'", "''")}'" : "#{key}#{value}"
  end
  values = placeholder_values(quoted, language_of(md, text))
  text = (quoted + text[front_matter.length..]).gsub(PLACEHOLDER) { |name| values.fetch(name[1..-2], name) }

  open_placeholders = text.scan(PLACEHOLDER).uniq
  warn "\e[1;33m#{md}: still to be filled in: #{open_placeholders.join(', ')}\e[0m" if open_placeholders.any?
  text
end

# Images missing next to the document are taken from the `res` folder next to mdletter.
def shared_image_options(front_matter)
  %w[photo signature].flat_map do |key|
    file = front_matter[/^#{key}: *(.+?) *$/, 1]
    next [] if file.nil? || File.exist?(file)

    shared = File.join(SHARED_RES, file)
    raise "Missing #{key} '#{file}' (neither here nor in '#{SHARED_RES}/')!" unless File.exist?(shared)
    ['--metadata', "#{key}=#{Pathname.new(shared).relative_path_from(Pathname.pwd)}"]
  end
end

# `hard_line_breaks: true` in the front matter keeps the line breaks of the text.
def pandoc_options_for(md, text)
  front_matter = front_matter_of(text)
  reader = 'markdown+lists_without_preceding_blankline'
  reader += '+hard_line_breaks' if front_matter.match?(/^hard_line_breaks: true$/)
  css, layout = template_for(template_name_for(md))
  ['--from', reader, *shared_image_options(front_matter), *css.flat_map { |f| ['--css', f] }, '--template', layout]
end

# "Abschlusszeugnis der Berufsschule" => "abschlusszeugnis-berufsschule"
def attachment_key(name)
  words = name.downcase.gsub(/[äöüß]/, 'ä' => 'ae', 'ö' => 'oe', 'ü' => 'ue', 'ß' => 'ss')
              .unicode_normalize(:nfd).gsub(/\p{Mn}/, '').scan(/[a-z0-9]+/)
  (words - FILLER_WORDS).join('-').sub(/\Aabiturs?zeugnis/, 'abizeugnis')
end

# The PDF for an entry of the letter's `attachments`, or nil. The CV is the one
# compiled from the document folder, preferably in the letter's language.
def attachment_file(name, language)
  key = attachment_key(name)
  if CV_NAMES.include?(key)
    cv = ["cv-#{language}.pdf", 'cv.pdf', *Dir['cv-*.pdf'].sort].find { |f| File.exist?(f) }
    return cv if cv
  end

  files = ['.', 'attachments', File.join(SHARED_RES, 'attachments')].flat_map { |dir| Dir[File.join(dir, '*.pdf')].sort }
  exact = files.find { |f| attachment_key(File.basename(f, '.pdf')) == key }
  return exact if exact

  # "Prüfungszeugnis Bachelor of Arts" may be pruefungszeugnis-uni.pdf if no
  # other file starts with that word.
  close = files.select { |f| attachment_key(File.basename(f, '.pdf')).split('-').first == key.split('-').first }
  return unless close.map { |f| File.basename(f) }.uniq.one?

  warn "\e[1;33m'#{name}': no exact match, taking #{File.basename(close.first)}\e[0m"
  close.first
end

# The entries of the letter's `attachments` and their PDFs (nil if missing).
def attachments_of(md, text)
  metadata = YAML.safe_load(front_matter_of(text), permitted_classes: [Date]) || {}
  names = Array(metadata['attachments']).flat_map { |entry| entry.to_s.split(/\s*,\s*/) }
  names.to_h { |name| [name, attachment_file(name, language_of(md, text))] }
end

def missing_attachments_message(attachments)
  missing = attachments.select { |_, file| file.nil? }.keys
  "No PDF found for these attachments: #{missing.join(', ')}" if missing.any?
end

def in_target(&block)
  Dir.chdir(TARGET_DIR, &block)
end

task :default => :all

desc 'rm *.pdf *.html *.log'
task :clean do
  in_target do
    Dir['*.{log,pdf,html}'].each do |file|
      rm_f file
    end
  end
end

desc 'md => html => pdf'
task :all do
  in_target do
    @chromish = sensible_browser_binary
    Dir['*.md'].sort.each do |md|
      next if %w[README.md NOTES.md].include? md
      next if File.symlink?(md) && File.exist?(File.join('.', File.readlink(md)))

      name = File.basename(md, '.md')

      puts "\e[1;34m#{md} => #{name}.html\e[0m"
      text = source_of(md)
      cmd = ['pandoc', '-o', "#{name}.html", '--standalone', *pandoc_options_for(md, text)]
      puts "#{cmd.join(' ')} < #{md}"
      IO.popen(cmd, 'w', external_encoding: 'UTF-8') { |pandoc| pandoc.write(text) }
      raise "pandoc failed for '#{md}'!" unless $?.success?

      message = missing_attachments_message(attachments_of(md, text)) if name == 'letter'
      warn "\e[1;31m#{md}: #{message}\e[0m" if message

      puts "\e[1;34m#{md} => #{name}.pdf\e[0m"
      cmd = [@chromish, '--headless', '--disable-gpu', '--no-pdf-header-footer', '--no-margins', "--print-to-pdf=#{name}.pdf", "#{name}.html"]
      puts cmd.join(' ')
      system(*cmd, exception: true)
    end
  end
end

desc 'letter.pdf + the attachments it lists => single file'
task :collate do
  in_target do
    raise "No letter.md in '#{Dir.pwd}'!" unless File.exist?('letter.md')
    raise 'No letter.pdf yet; run the `all` task first!' unless File.exist?('letter.pdf')

    # An outdated one must not pass for the current application.
    rm_f %w[collation.pdf attachments.pdf]
    attachments = attachments_of('letter.md', source_of('letter.md'))
    message = missing_attachments_message(attachments)
    raise message if message

    attachments.each { |name, file| puts "#{name} => #{file}" }
    outname = 'collation.pdf'
    cmd = ['pdfunite', 'letter.pdf', *attachments.values.uniq, outname]
    puts cmd.join(' ')
    system(*cmd, exception: true)

    # Just the attachments, without the letter and the CV that the letter may list.
    others = attachments.reject do |name, file|
      CV_NAMES.include?(attachment_key(name)) || File.basename(file) == 'letter.pdf'
    end.values.uniq
    if others.any?
      cmd = ['pdfunite', *others, 'attachments.pdf']
      puts cmd.join(' ')
      system(*cmd, exception: true)
    end
  end
end

if ARGV.last && !ARGV.last.start_with?('-') && !Rake::Task.task_defined?(ARGV.last.sub(/\[.*/, '')) && File.directory?(ARGV.last)
  TARGET_DIR = File.expand_path(ARGV.pop)
else
  TARGET_DIR = Dir.pwd
end
