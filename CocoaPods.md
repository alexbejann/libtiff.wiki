Wiki inspired from [ngageopoint/PROJ](https://github.com/ngageoint/PROJ/wiki/CocoaPods)
libtiff

# LibTIFF
* [Download](https://download.osgeo.org/libtiff/) and build the libtiff
```
% ./configure
% make
% su
# make install
```
Check [this](http://www.simplesystems.org/libtiff/build.html) for more.

# Setup 
* Sync the fork with [OSGeo/PROJ](https://github.com/OSGeo/PROJ)
* Go to the desired [release](https://github.com/OSGeo/PROJ/releases) tag
* Create a new branch on the fork from the release tag commit
  * branch_name potentially as ```x.x.x_release``` to be used for ```x.x.x release/tag``` and ```x.x.x.x patch``` releases/tags as needed
  * ```git branch branch_name <commit-hash>```
  * ```git push origin branch_name```
* Update the branch with additional [files and changes](https://github.com/alexbejann/PROJ/wiki/CocoaPods#files-and-changes)
* Test using lint locally
* Create a [release](https://github.com/alexbejann/libtiff/releases) to match the libtiff release (x.x.x or x.x.x.x for patch releases)
* Test using ```lint spec```
* Deploy to trunk

# Files and Changes

[Changes for CocoaPods](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release) on the new branch.
_Note: I decided to no use libport in the end even though I created the podspec for it._
* Removed libport from [libtiff/mkg3states.c](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#:~:text=//%20%23include%20%22libport.h%22)
* Removed [libtiff/tif_win32.c](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#diff-2efafff6bd57c9e859ccadaaa3971045a62e532a059c1fc7d6420c0826227fd2)
* Added [libtiff/tiffconf.h](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#diff-955b6bd69ebaf1e9370491b7969bd5ea04a53862bcb36c72ade110ea0ee9ac41)
* Added [libtiff/tif_config.h](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#diff-3974637d800dc9a9d76c27191d44fda392e8e2f5c94ea6be4fa98c250b2c9a0a)
* Added return type ```void``` to [libtiff/mkspans.c](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#diff-13fe82046e6de7904ab84e4f98fa8269beb65efc63ae0d1f7359afc75f3b60e8)
* Added [libtiff/tiffvers.h](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#diff-053297be6c5d05154a99c7e007348381ee1e06064d62943476e8cb9fee5832cc)
* Added [libtiff.podspec](https://github.com/libsdl-org/libtiff/compare/master...alexbejann:libtiff:4.6.2_release#diff-da4b3d64ef84d3004f2d06d2dc0c53c343dd7d73819358f007f90829e3343e80)

# Build & Deploy

[CocoaPod Specs](https://github.com/CocoaPods/Specs/tree/be93337d2b886b781f0aa0ca8c7af2e0caed587f/Specs/1/9/2/libtiff/4.6.2)

lint locally:

```pod lib lint libtiff.podspec  --use-libraries --allow-warnings```

lint release:

```pod spec lint libtiff.podspec  --use-libraries --allow-warnings```

deploy to trunk:

```pod trunk push libtiff.podspec  --use-libraries --allow-warnings```
