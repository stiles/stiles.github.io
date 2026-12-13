require "html-proofer"
require "yaml"

desc "Build the site and check HTML, local links and portfolio media"
task :test do
  sh "bundle exec jekyll build"
  HTMLProofer.check_directory("_site", disable_external: ENV["EXTERNAL"] != "1").run

  projects = YAML.load_file("_data/projects.yml")
  home = Nokogiri::HTML5.parse(File.read("_site/index.html"))
  abort "Only one project can be featured" if projects.count { |p| p["featured"] } > 1
  unless home.css(".work-card, .featured").size == projects.size
    abort "Missing project on homepage. Check bucket names in _data/projects.yml"
  end

  # HTMLProofer checks img tags, but the browser may choose another source.
  home.css("source[srcset], source[src], video[poster]").each do |element|
    path = element["srcset"] || element["src"] || element["poster"]
    abort "Missing portfolio media: #{path}" unless File.file?(File.join("_site", path))
  end
end
