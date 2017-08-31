## Compiling for Android

As mentioned [on the bitbucket luciad/libgpkg repo](https://bitbucket.org/luciad/libgpkg/wiki/CompilationInstructions), an Android.mk file is provided to assist in compiling the C/C++ source into shared object libs that can be included in an Android project.

Compiling the C/C++ source into shared object libs isn't too complicated:

  1. Follow the steps [here](https://developer.android.com/ndk/guides/index.html#download-ndk) to make sure you have the NDK and required tools downloaded
  2. Clone this repo
  3. From the repository root, you can run the below command which will compile using the default [`APP_PLATFORM`](https://developer.android.com/ndk/guides/application_mk.html#var)

    sh ~/Library/Android/sdk/ndk-bundle/ndk-build NDK_PROJECT_PATH=. APP_BUILD_SCRIPT=Android.mk

For more configuration options, you could specify [more build variables in an Application.mk](https://developer.android.com/ndk/guides/application_mk.html#var)

    # Application.mk
    
    APP_STL := stlport_static
    APP_ABI := all
    APP_PLATFORM := android-16

Then you can use that file in your sh command

    sh ~/Library/Android/sdk/ndk-bundle/ndk-build NDK_PROJECT_PATH=. APP_BUILD_SCRIPT=Android.mk NDK_APPLICATION_MK=Application.mk

The created shared object files appear in `libgpkg/libs/<abi>/libgpkg.so`