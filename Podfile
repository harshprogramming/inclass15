platform :osx, '11.0'   # use '10.13' if you really need the minimum

ENV['COCOAPODS_DISABLE_STATS'] = 'true'

project 'Runner', {
  'Debug' => :debug,
  'Profile' => :release,
  'Release' => :release,
}

def flutter_root
  generated_xcode_build_settings_path = File.expand_path(File.join('..', 'Flutter', 'ephemeral', 'Flutter-Generated.xcconfig'), __FILE__)
  unless File.exist?(generated_xcode_build_settings_path)
    raise 'Generated.xcconfig must exist. Run `flutter pub get` first.'
  end
  File.foreach(generated_xcode_build_settings_path) do |line|
    matches = line.match(/FLUTTER_ROOT\=(.*)/)
    return matches[1] if matches
  end
  raise 'Could not find FLUTTER_ROOT.'
end

require File.expand_path(File.join('packages', 'flutter_tools', 'bin', 'podhelper'), flutter_root)

flutter_macos_podfile_setup

target 'Runner' do
  use_frameworks!
  use_modular_headers!

  flutter_install_all_macos_pods File.dirname(File.realpath(__FILE__))
end

# SINGLE post_install hook (ASCII quotes only)
post_install do |installer|
  # Keep Flutter’s extra settings
  flutter_additional_macos_build_settings(installer)

  # Force a consistent macOS deployment target on all pods
  installer.pods_project.targets.each do |t|
    t.build_configurations.each do |config|
      config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '11.0'  # or '10.13'
    end
  end
end
