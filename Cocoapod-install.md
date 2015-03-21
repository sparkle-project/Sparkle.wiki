Installing with cocoapods is identical to the [normal install](https://github.com/sparkle-project/Sparkle/wiki#basic-setup) except for step 1.

**1. Add the Sparkle framework to your project**

* add the cocoapod

`pod 'Sparkle', '~> 1.9'`

* the sparkle framework must be signed. If you dragged a framework manually to your project, this would be handled automatically, but cocoapods don't seem to support that.

Instead, add a 'run script' build file and enter the following script

```
LOCATION="${BUILT_PRODUCTS_DIR}"/"${FRAMEWORKS_FOLDER_PATH}"`

IDENTITY="Developer ID Application: Hobbyist Software"`

codesign --verbose --force --sign "$IDENTITY" "$LOCATION/Sparkle.framework/Versions/A"`
```

(you'll need to enter your own iTunes identity)

* That's all. Build your project to confirm that it builds and signs the framework.

now continue with the [basic setup](https://github.com/sparkle-project/Sparkle/wiki#2-set-up-a-sparkle-updater-object)