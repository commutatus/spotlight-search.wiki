app/javascript/packs/application.js
```
require('spotlight_search')
```

lib/webpack_helper.rb
```
class WebpackHelper
  class << self
    def my_gem_js(path)
      File.join(Gem.loaded_specs['my_gem'].full_gem_path, 'app/assets/javascripts/my_gem/', path)
    end
    def my_gem_css(path)
      File.join(Gem.loaded_specs['my_gem'].full_gem_path, 'app/assets/stylesheets/my_gem/', path)
    end
  end
end
```

config/webpacker.yml
```
webpack_compile_output: true

resolved_gems_output_path: '/tmp/_add_gem_paths.js'
resolved_gems: [
  'spotlight_search'
]
```

config/webpack/environment.js
```
const { add_paths_to_environment } = require(
  // `${environment.plugins.get('Environment').defaultValues["PWD"]}/config/environments/_add_gem_paths`
  `/tmp/_add_gem_paths`
)
add_paths_to_environment(environment)
```

config/initializers/webpacker_gem_assets.rb
```
# config/initializers/webpacker_gem_assets.rb
def default_assets_path
  'app/assets/javascripts'
end
def output_path
  Webpacker.config.send(:data)[:resolved_gems_output_path] || '/tmp/_add_gem_paths.js'
end
def resolve_gem_path(gem)
  if gem.present?
    gem_path = Gem.loaded_specs[gem]&.full_gem_path
    if gem_path.present?
      return "#{gem_path}/#{default_assets_path}"
    end
  end
  abort("Gem '#{gem}' not found, please check webpacker config (#{Webpacker.config.config_path})")
end
buffer = []
buffer << "
/*
 * THIS IS A GENERATED FILE.
 * DO NOT CHECK IT INTO SOURCE CONTROL
 */
function add_paths_to_environment(environment) {".strip
resolved_gems = Webpacker.config.send(:data)[:resolved_gems]
if resolved_gems.any?
  buffer << "\n  environment.resolvedModules.add(\n"
  buffer << resolved_gems.map do |gem|
    "    { key: 'gem-#{gem}', value: '#{resolve_gem_path(gem)}' }"
  end.join(",\n")
  buffer << "\n  )\n"
end
buffer << "}\nexports.add_paths_to_environment = add_paths_to_environment\n"
File.write(
  output_path,
  buffer.join
)
module WebpackerGemAssets
  def resolved_paths
    self.send(:data)[:resolved_gems].map do |gem|
      resolve_gem_path gem
    end.compact.concat(super)
  end
end
class Webpacker::Configuration
  prepend WebpackerGemAssets
end
```