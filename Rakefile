require 'date'
require 'pathname'

SHARED_TEMPLATES = File.join(__dir__, 'templates')
SHARED_RES = File.join(__dir__, 'res')
PLACEHOLDER = /\{[A-Z][A-Z_]*\}/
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

def today_in(language)
  today = Date.today
  return today.strftime('%-d %B %Y') if language == 'en'

  "#{today.day}. #{GERMAN_MONTHS[today.month - 1]} #{today.year}"
end

# The Markdown with {DATE} replaced by today's date. Other placeholders are kept,
# but quoted in the front matter, where YAML would take the braces for a mapping.
def source_of(md)
  text = File.read(md, encoding: 'UTF-8')
  text = text.gsub('{DATE}', today_in(language_of(md, text)))
  open_placeholders = text.scan(PLACEHOLDER).uniq
  warn "\e[1;33m#{md}: still to be filled in: #{open_placeholders.join(', ')}\e[0m" if open_placeholders.any?

  front_matter = front_matter_of(text)
  quoted = front_matter.gsub(/^( *- |[\w-]+: +)([^'"\n].*)$/) do
    key, value = $1, $2
    value.match?(PLACEHOLDER) ? "#{key}'#{value.gsub("'", "''")}'" : "#{key}#{value}"
  end
  quoted + text[front_matter.length..]
end

# Images missing next to the document are taken from mdletter's `res` folder.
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

      puts "\e[1;34m#{md} => #{name}.pdf\e[0m"
      cmd = [@chromish, '--headless', '--disable-gpu', '--no-pdf-header-footer', '--no-margins', "--print-to-pdf=#{name}.pdf", "#{name}.html"]
      puts cmd.join(' ')
      system(*cmd, exception: true)
    end
  end
end

desc '*.pdf => single file'
task :collate do
  in_target do
    outname = 'collation.pdf'
    infiles = Dir['*.pdf'] - [outname]
    cmd = ['gs', '-dBATCH', '-dNOPAUSE', '-q', '-sDEVICE=pdfwrite', "-sOutputFile=#{outname}", *infiles.sort]
    puts cmd.join(' ')
    system(*cmd, exception: true)
  end
end

if ARGV.last && !ARGV.last.start_with?('-') && !Rake::Task.task_defined?(ARGV.last.sub(/\[.*/, '')) && File.directory?(ARGV.last)
  TARGET_DIR = File.expand_path(ARGV.pop)
else
  TARGET_DIR = Dir.pwd
end
