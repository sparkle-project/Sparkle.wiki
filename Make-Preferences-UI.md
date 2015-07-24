h3. MakePreferencesUI

# <strong>Add the updater to your preferences</strong>
** Open up your preferences nib in Interface Builder.
** Drag a generic Object (a blue cube) from the Library to your document.
** Select this object in your document window, and under the Information tab of the inspector, set the class of the object to <code>SUUpdater</code>. This will instantiate your Sparkle updater object.
# <strong>Enable automatic checking</strong>
** Drag a check button from the Library to your document.
** Set the title to something like "Automatically check for updates".
** Select the check button, and under the Bindings tab, select Value.
** Check the Bind to: check button, choose <code>Updater</code> from the popup, and set the Model Key Path to <code>automaticallyChecksForUpdates</code>.
# <strong>Update check interval</strong>
** Drag a popup button from the Library to your document.
** Set the titles of the menu items to e.g. "Hourly", "Daily", "Weekly", "Monthly".
** Set the tags of the menu items to the corresponding times in seconds, e.g. 3600, 86400, 604800, 2629800.
** Select the popup button, and under the Bindings tab, select Selected Tag.
** Check the Bind to: check button, choose <code>Updater</code> from the popup, and set the Model Key Path to <code>updateCheckInterval</code>.
** Select Enabled, check the Bind to: check button, choose <code>Updater</code> from the popup, and set the Model Key Path to <code>automaticallyChecksForUpdates</code>.
# <strong>Other preferences</strong>
** Follow directions similar to 2. to bind a check button to <code>sendsSystemProfile</code> or <code>automaticallyDownloadsUpdates</code>. See "section 2 of Customization":customization for details on the available keys.
# <strong>Preferences for non-app bundles</strong>

These directions do not work for non-app bundles, as the updater you add to the nib will be the <code>sharedUpdater</code> for the application bundle. To be able to bind to the updater for your bundle, you can add the following accessor to your preferences controller (the owner of the nib):
<pre><code>- (SUUpdater **)updater {
    return [SUUpdater updaterForBundle:[NSBundle bundleForClass:[self class]]];
}
</code></pre>
Then just bind the controls to the File's Owner, and start the Model Key Path with updater., e.g. updater.automaticallyChecksForUpdates.

h3. Watch out for preference caching

OS X caches plist files in <code>~/Library/Preferences</code>, so don't edit them directly. If you want to tweak these files for testing (e.g. change last update check date), use "PrefsEditor":http://www.tempel.org/PrefsEditor or the <code>defaults</code> command.