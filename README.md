# Rs-Chat10k
create apps
plugins {
 id("com.android.application") version "8.5.2" apply false
 id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

 <uses-permission android:name="android.permission.INTERNET" />
 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

 <application
 android:allowBackup="true"
 android:icon="@mipmap/ic_launcher"
 android:label="@string/app_name"
 android:networkSecurityConfig="@xml/network_security_config"
 android:supportsRtl="true"
 android:theme="@style/Theme.AddaChat">

 <activity
 android:name=".MainActivity"
 android:exported="true"
 android:configChanges="orientation|screenSize|keyboardHidden"
 android:windowSoftInputMode="adjustResize">
 <intent-filter>
 <action android:name="android.intent.action.MAIN" />
 <category android:name="android.intent.category.LAUNCHER" />
 </intent-filter>
 </activity>
 </application>
</manifest>https://github.com/Bot-all-07/Rs-Chat10k/edit/main/README.md
