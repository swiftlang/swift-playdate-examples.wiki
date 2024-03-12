Get the software needed to build games for the Playdate in Swift. 

## Overview

To build games for the Playdate, you will need to download a Swift toolchain and the Playdate SDK, and then clone and update the configuration of this package.  

## Download and install a Swift nightly toolchain

1. Navigate to the Swift.org > Downloads > Snapshots > Trunk Development (main) subsection of the [Swift.org downloads page](https://www.swift.org/download/#snapshots) using your preferred browser.
2. Select the Xcode "Universal" link to download the latest Swift nightly toolchain.
<img width="1112" alt="A screenshot of the swift.org downloads page in Safari focused on the Snapshots subheading." src="https://github.com/apple/swift-playdate-examples/assets/9739930/efaf4c83-b3e9-4d95-bebf-b92655f5f732">

3. Open and install the Swift nightly toolchain package. This file should have a name in the format "swift-DEVELOPMENT-SNAPSHOT-202X-XX-XX-a-osx.pkg". Installing this package requires administrative privileges and may open a password or Touch ID prompt.
<img width="1112" alt="A screenshot of the downloaded Swift nightly toolchain package in Finder." src="https://github.com/apple/swift-playdate-examples/assets/9739930/3a3aedf5-b010-4c27-922c-395abf1a4508">

4. You should see the following window if the Swift nightly toolchain was installed successfully: 
<img width="735" alt="A screenshot of the Swift nightly toolchain package installer success screen." src="https://github.com/apple/swift-playdate-examples/assets/9739930/d038af62-fc08-42c8-8084-1a4ff2b34527">

## Download and install the Playdate SDK
 
1. Navigate to the Play.date > Dev [page](https://play.date/dev/) using your preferred browser.

2. Read and agree to the License then check the the "I agree to the Playdate SDK License." checkmark box. Select "Download Playdate SDK 2.1.1" to download the SDK.
<img width="1112" alt="A screenshot of the play.date/dev downloads page in Safari." src="https://github.com/apple/swift-playdate-examples/assets/9739930/317dbbbf-4e5c-4013-b7b2-2ec21e327996">

3. Open and install the Playdate SDK package. Installing this package requires administrative privileges and may open a password or Touch ID prompt.
<img width="1112" alt="A screenshot of the downloaded SDK package in Finder." src="https://github.com/apple/swift-playdate-examples/assets/9739930/8407dc43-72ce-4d65-aac8-1407469672fa">

> Note: Installing the Playdate SDK will also install an ARM GCC Toolchain under `/usr/local/bin`, as well as the Xcode Command Line Tools if they are not already present on your host machine.

4. You should see the following window if the Playdate SDK was installed successfully: 
<img width="732" alt="A screenshot of the Playdate SDK package installer success screen." src="https://github.com/apple/swift-playdate-examples/assets/9739930/e8796b4e-7f23-4cbd-b46f-7142ac1ddd91">

5. The installed Playdate SDK can be found under `$HOME/Developer/PlaydateSDK`.
```console
$ ls $HOME/Developer/PlaydateSDK
C_API                       Designing for Playdate.html Inside Playdate             PlaydateSDK.docset          SDK_LICENSE.md
CoreLibs                    Disk                        Inside Playdate with C.html README.md                   VERSION.txt
Designing for Playdate      Examples                    Inside Playdate.html        Resources                   bin
```
<img width="1112" alt="A screenshot of a Terminal application showing the result of the ls command." src="https://github.com/apple/swift-playdate-examples/assets/9739930/7cec2e1f-ffd8-457d-aeeb-d0f90847942e">

## Clone and configure the Swift Playdate package

1. Clone this repository from GitHub to your local machine, using a Git client or the `git` command-line tool.

```console
$ git clone https://github.com/apple/swift-playdate-examples.git
Cloning into 'swift-playdate-examples'...
remote: Enumerating objects: 654, done.
remote: Counting objects: 100% (312/312), done.
remote: Compressing objects: 100% (146/146), done.
remote: Total 654 (delta 188), reused 214 (delta 128), pack-reused 342
Receiving objects: 100% (654/654), 7.71 MiB | 400.00 KiB/s, done.
Resolving deltas: 100% (269/269), done.
$ cd swift-playdate-examples/
```

2. Find the name of your downloaded Swift toolchain. The toolchain name can be found under the `CFBundleIdentifier` key in the `Info.plist` file found at the root of the toolchain.

  You can retrieve the toolchain's name by running the following command in your terminal:
  ```console
  $ plutil -extract CFBundleIdentifier raw -o - /Library/Developer/Toolchains/swift-latest.xctoolchain/Info.plist
  org.swift.59202312211a
  ```

  <img width="1112" alt="A screenshot of a Terminal application showing the result of the plutil command." src="https://github.com/apple/swift-playdate-examples/assets/9739930/855bed6c-451b-4103-b8ae-818d9f734b74">


3. Specify your toolchain name in the `Example/swift.mk` file. Edit `swift.mk` in the `Examples` directory to set `TOOLCHAINS := "<your Swift nightly toolchain name>"` before the `TOOLCHAINS` check. The following example diff uses the name `"org.swift.59202312211a"`.

```diff
diff --git a/Examples/swift.mk b/Examples/swift.mk
index e933a3a..c546c8f 100644
--- a/Examples/swift.mk
+++ b/Examples/swift.mk
@@ -13,6 +13,7 @@ endif

 include $(SDK)/C_API/buildsupport/common.mk

+TOOLCHAINS := "org.swift.59202312211a"
 ifeq ($(TOOLCHAINS),)
 $(error Swift nightly toolchain not found; set ENV value TOOLCHAINS)
 endif
```

> Note: You can alternatively set `TOOLCHAINS` as an environment variable instead of editing `swift.mk` when building with `make` or `swift build`, but this will not work when building with a graphical editor.
