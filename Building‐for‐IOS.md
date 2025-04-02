# Create release assets
### 1. Clean previous build

```
rm -rf prebuilt/
rm -rf .tmp/
```

### 2. Rebuild with XCFramework flag

```
./ios.sh \
  --xcframework \
  --enable-swscale \
  --enable-videotoolbox \
  --enable-avfoundation \
  --enable-zlib \
  --enable-bzlib \
  --enable-iconv \
  --enable-audiotoolbox \
  --enable-pic \
  --enable-optimizations \
  --enable-neon \
  --enable-asm \
  --enable-small \
  --disable-debug \
  --disable-programs \
  --disable-postproc \
  --disable-doc \
  --disable-htmlpages \
  --disable-manpages \
  --disable-podpages \
  --disable-txtpages
```

### 3. Zip output files

```
cd prebuilt/bundle-apple-xcframework-ios
zip -r ../ffmpeg-kit-min-6.0.2-ios-xcframework.zip *.xcframework
```

# Create a new [release](https://github.com/getnexar/ffmpeg-kit/releases) for the repository

1. Release title: "FFmpeg Kit 6.x.y"
2. Tag name: v6.x.y
3. Upload the ffmpeg-kit-min-6.x.y-ios-xcframework.zip file as a release asset

Upon completion, the release bundle whould be available at:

```
https://github.com/getnexar/ffmpeg-kit/releases/download/v6.x.y/ffmpeg-kit-min-6.x.y-ios-xcframework.zip
```

# Update CocoaPods dependency

### 1. Update `ffmpeg-kit-ios-min.podspec`

```
Pod::Spec.new do |s|
  s.name             = 'ffmpeg-kit-ios-min'
  s.version          = '6.x.y'
  s.summary          = 'FFmpeg Kit iOS Min Shared Framework'
  s.description      = 'FFmpeg Kit iOS Min package with minimal external libraries.'
  s.homepage         = 'https://github.com/getnexar/ffmpeg-kit'
  s.license          = {
    :type => 'LGPL-3.0',
    :text => 'FFmpeg Kit is licensed under the LGPL v3.0. Please refer to the license terms at https://www.gnu.org/licenses/lgpl-3.0.html'
  }
  s.author           = { 'Nexar' => 'mobile@getnexar.com' }
  s.platform         = :ios, '12.1'
  s.requires_arc     = true
  
  s.source           = {
    :http => 'https://github.com/getnexar/ffmpeg-kit/releases/download/v6.x.y/ffmpeg-kit-min-6.x.y-ios-xcframework.zip'
  }
  
  s.libraries        = ['z', 'bz2', 'c++', 'iconv']
  
  s.ios.frameworks   = [
    'AudioToolbox',
    'AVFoundation',
    'CoreMedia',
    'VideoToolbox'
  ]
  
  s.ios.vendored_frameworks = [
    'ffmpegkit.xcframework',
    'libavcodec.xcframework',
    'libavdevice.xcframework',
    'libavfilter.xcframework',
    'libavformat.xcframework',
    'libavutil.xcframework',
    'libswresample.xcframework',
    'libswscale.xcframework'
  ]
end
```
### 2. Verify changes

```
pod spec lint ffmpeg-kit-ios-min.podspec
```