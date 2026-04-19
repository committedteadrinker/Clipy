platform :osx, '12.0'
use_frameworks!

target 'Clipy' do

  # Application
  pod 'PINCache'
  pod 'Sauce'
  pod 'Sparkle'
  pod 'RealmSwift'
  pod 'RxCocoa'
  pod 'RxSwift'
  pod 'LoginServiceKit', :git => 'https://github.com/Clipy/LoginServiceKit.git'
  pod 'KeyHolder'
  pod 'Magnet'
  pod 'RxScreeen'
  pod 'AEXML'
  pod 'LetsMove'
  pod 'SwiftHEXColors'
  # Utility
  pod 'BartyCrouch'
  pod 'SwiftLint'
  pod 'SwiftGen'

  target 'ClipyTests' do
    inherit! :search_paths

    pod 'Quick'
    pod 'Nimble'

  end

end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['MACOSX_DEPLOYMENT_TARGET'] = '12.0'
      config.build_settings.delete('EXCLUDED_ARCHS')
    end
  end

  # Patch LoginServiceKit for Xcode 26 SDK:
  #  1. LSSharedFileListCopySnapshot is now nullability-audited (returns Unmanaged<CFArray>?).
  #  2. kLSSharedFileList* constants are unowned globals — must use takeUnretainedValue;
  #     takeRetainedValue over-releases and crashes objc_retain under Xcode 26's stricter runtime.
  # Upstream has not been updated; this keeps the pod buildable and non-crashing after every `pod install`.
  lsk_file = File.join(installer.sandbox.pod_dir('LoginServiceKit'), 'Lib/LoginServiceKit/LoginServiceKit.swift')
  if File.exist?(lsk_file)
    original = File.read(lsk_file)
    patched = original
      .gsub(
        'LSSharedFileListCopySnapshot(loginItemList, nil).takeRetainedValue()',
        'LSSharedFileListCopySnapshot(loginItemList, nil)?.takeRetainedValue() ?? NSArray()'
      )
      .gsub(
        'kLSSharedFileListSessionLoginItems.takeRetainedValue()',
        'kLSSharedFileListSessionLoginItems.takeUnretainedValue()'
      )
      .gsub(
        'kLSSharedFileListItemBeforeFirst.takeRetainedValue()',
        'kLSSharedFileListItemBeforeFirst.takeUnretainedValue()'
      )
    if patched != original
      File.write(lsk_file, patched)
      puts "[post_install] Patched LoginServiceKit.swift for Xcode 26 SDK nullability + CF constant retain semantics"
    end
  end
end
