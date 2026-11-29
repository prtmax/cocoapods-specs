# CocoaPods Specs

Organization CocoaPods Spec Repo hosting verified podspecs and GitHub Release binary mirrors for third-party Apple pods whose upstream CDNs are unavailable or unreliable.

## Usage

Add this repository above the official CocoaPods CDN trunk at the top of your `Podfile`:

```ruby
source 'https://github.com/prtmax/cocoapods-specs.git'
source 'https://cdn.cocoapods.org/'
```

CocoaPods resolves mirrored pod versions from this repository first (with SHA-256 verification) and falls back to the official CDN trunk for all other dependencies.

## Mirrored Pods

| Pod | Versions | Release Tag |
| --- | --- | --- |
| `onnxruntime-c` | `1.19.0`, `1.23.0` | `onnxruntime-1.19.0`, `onnxruntime-1.23.0` |
| `onnxruntime-objc` | `1.19.0`, `1.23.0` | `onnxruntime-1.19.0`, `onnxruntime-1.23.0` |
| `OpenCV` | `4.13.0` | `opencv-4.13.0` |

The ONNX Runtime archives include their licenses. The OpenCV release provides the Apache-2.0 license alongside the unchanged upstream archive.
