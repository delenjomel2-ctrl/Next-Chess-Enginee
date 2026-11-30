name: Build Tal-Bot OEX APK
on: workflow_dispatch: push: branches: [ main, master ]
jobs: build: runs-on: ubuntu-latest
steps: - name: Checkout repository uses: actions/checkout@v4
- name: Set up JDK 17 uses: actions/setup-java@v4 with: java-version: '17' distribution:
'temurin'
- name: Setup Android SDK & NDK uses: android-actions/setup-android@v3
- name: Install NDK run: sdkmanager --install "ndk;26.1.10909125"
- name: Compile tal_engine.cpp to Android arm64-v8a & armeabi-v7a run: |
NDK_BIN=$ANDROID_HOME/ndk/26.1.10909125/toolchains/llvm/prebuilt/linux-x86_64/bin
mkdir -p app/src/main/jniLibs/arm64-v8a mkdir -p app/src/main/jniLibs/armeabi-v7a
# Compile 64-bit ARM (Modern Android phones) $NDK_BIN/aarch64-linux-android24-clang++
-O3 -std=c++17 -static-libstdc++ tal_engine.cpp -o app/src/main/jniLibs/arm64-v8a/libtalbot.so
# Compile 32-bit ARM (Older Android phones) $NDK_BIN/armv7a-linux-androideabi24-clang++
-O3 -std=c++17 -static-libstdc++ tal_engine.cpp -o app/src/main/jniLibs/armeabi-v7a/libtalbot.so
- name: Initialize Gradle Wrapper & Build APK run: | gradle wrapper --gradle-version 8.5 chmod
+x gradlew ./gradlew assembleDebug
- name: Upload Downloadable APK uses: actions/upload-artifact@v4 with: name:
Tal-Bot-Chessis-APK path: app/build/outputs/apk/debug/app-debug.apk
plugins { id 'com.android.application' }
android { namespace 'com.talbot.chessengine' compileSdk 34
defaultConfig { applicationId "com.talbot.chessengine" minSdk 24 targetSdk 34 versionCode 1
versionName "1.0" }
buildTypes { release { minifyEnabled false } }
packagingOptions { jniLibs { useLegacyPackaging = true } } }
buildscript { repositories { google() mavenCentral() } dependencies { classpath
'com.android.tools.build:gradle:8.2.2' } }
allprojects { repositories { google() mavenCentral() } }
<?xml version="1.0" encoding="utf-8"?> <manifest
xmlns:android="http://schemas.android.com/apk/res/android"
package="com.talbot.chessengine">
<application android:allowBackup="true" android:label="Tal-Bot Chess Engine"
android:supportsRtl="true">
<!-- Open Exchange (OEX) Provider so Chessis automatically discovers Tal-Bot --> <provider
android:name="com.kalab.chess.enginesupport.ChessEngineProvider"
android:authorities="com.talbot.chessengine.provider" android:exported="true"> <intent-filter>
<action android:name="intent.chess.provider.ENGINE" /> </intent-filter> <meta-data
android:name="chess.provider.engine.list" android:resource="@xml/enginelist" /> </provider>
</application> </manifest>
<?xml version="1.0" encoding="utf-8"?> <engines> <engine name="Tal-Bot Speculative 1.0"
filename="libtalbot.so" protocol="uci" /> </engines>
```java
package com.kalab.chess.enginesupport;

import android.content.ContentProvider;
import android.content.ContentValues;
import android.content.res.AssetFileDescriptor;
import android.database.Cursor;
import android.net.Uri;
import android.os.ParcelFileDescriptor;
import java.io.File;
import java.io.FileNotFoundException;

public class ChessEngineProvider extends ContentProvider {
    @Override
    public boolean onCreate() {
        return true;
    }

    @Override
    public ParcelFileDescriptor openFile(Uri uri, String mode) throws FileNotFoundException {
        String nativeDir = getContext().getApplicationInfo().nativeLibraryDir;
        File engineFile = new File(nativeDir, "libtalbot.so");
        return ParcelFileDescriptor.open(engineFile, ParcelFileDescriptor.MODE_READ_ONLY);
    }

    @Override
    public AssetFileDescriptor openAssetFile(Uri uri, String mode) throws FileNotFoundException {
        ParcelFileDescriptor pfd = openFile(uri, mode);
        return new AssetFileDescriptor(pfd, 0, AssetFileDescriptor.UNKNOWN_LENGTH);
    }

    @Override public Cursor query(Uri u, String[] p, String s, String[] sa, String so) { return null; }
    @Override public String getType(Uri u) { return "application/octet-stream"; }
    @Override public Uri insert(Uri u, ContentValues v) { return null; }
    @Override public int delete(Uri u, String s, String[] sa) { return 0; }
    @Override public int update(Uri u, ContentValues v, String s, String[] sa) { return 0; }
}
```
