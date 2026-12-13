# Pods with a minimum below iOS 15

Some transitive pods of `Checkout-IOS` declare a deployment target below what current Xcode accepts. If the build fails with an `IPHONEOS_DEPLOYMENT_TARGET` error, raise them in the `post_install` hook of your Podfile:

```ruby
post_install do |installer|
  react_native_post_install(installer, config[:reactNativePath])

  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      current = config.build_settings['IPHONEOS_DEPLOYMENT_TARGET']
      if current && Gem::Version.new(current) < Gem::Version.new(min_ios_version_supported)
        config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = min_ios_version_supported
      end
    end
  end
end
```
