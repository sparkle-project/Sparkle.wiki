## What is Guided Package Installation?

Guided Package Installation allows Sparkle to download and install a package, `pkg`, or multi-package, `mpkg`, without user interaction.

## Deploying a Package

A guided installation occurs when Sparkle finds a `.sparkle_guide.plist` in the root of the download; the file contains the relative path of the installer package to install.

The file must be a property list and have a dictionary root. The only required key pair value is `package`.

The `package` key value pair must be set to a relative path to the package or multi-package to install. The path is relative to the guide file.

Example Contents of Sparkle Guide file:

	<?xml version="1.0" encoding="UTF-8"?>
	<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
	<plist version="1.0">
	<dict>
		<key>package</key>
		<string>My Package.pkg</string>
	</dict>
	</plist>

Example Path of Sparkle Guide file:

	/Volumes/MyUpdateDiskImage/.sparkle_guide.plist

The installer package is installed using Mac OS X's built-in command line installer, `/usr/sbin/installer`. No installation interface is shown to the user.

A guided installation can be started by applications other than the application being replaced. This is particularly useful where helper applications or agents are used.

## Mixing Apps and Packages

With guided installation it is possible to distribute a single disk image or compressed archive containing both an application and a package.

Imagine the following MyApp bundle of files:

    MyApp-Disk-Image/
    MyApp-Disk-Image/MyApp.app
    MyApp-Disk-Image/.MyApp.pkg
    MyApp-Disk-Image/.sparkle_guide.plist

The disk image, or archive, contains three items:

- an application
- a package (invisible because of the `.` prefix)
- a guided install file (invisible because of the `.` prefix)

When a user downloads and expands the disk image, they will see only the application. The package and the guide file are invisible in the Finder.

When Sparkle downloads and examines the disk image, the guided install file will be found and the package will be installed. The application will be ignored.

In this example, the `.sparkle_guide.plist` contains the following:

	<?xml version="1.0" encoding="UTF-8"?>
	<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
	<plist version="1.0">
	<dict>
		<key>package</key>
		<string>.MyApp.pkg</string>
	</dict>
	</plist>