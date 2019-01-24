BrewBuddy build on macOS (Darwin).
# How to build / setup

1. Make sure you have installed xcode
1. Follow instructions for xcode command line tools as described on http://wiki.freepascal.org/Installing_Lazarus_on_MacOS_X -> Step 2. Xcode Command Line Tools
1. Download fpcupdeluxe on https://github.com/LongDirtyAnimAlf/fpcupdeluxe/releases -> fpcupdeluxe-x86_64-darwin-cocoa.zip
1. Install lazarus + fpc by opening the fpcupdeluxe, and clicking on the button "Install/update FPC+Laz" and be patient for a while
1. Now checkout this pr
1. Start lazarus and open the file "brewbuddy_osx.lpi"
1. Open the Options in the Project Inspector
1. Navigate to "Project Options" -> "Application" and click on the button "Create application bundle" in the section "For macOS (Darwin)"
1. After that, open your terminal and navigate to the project base folder
1. Run ./Darwin-copy-resources-to-bundle.sh, which will copy the needed files from Misc to the application bundle
1. Run the application by clicking on the play button