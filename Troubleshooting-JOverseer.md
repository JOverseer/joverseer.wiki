# How do I find out which version of jOverseer I have running?
When jOverseer is running, select the Menu item 'Help' and then 'About'. The keyboard shorcut is Alt-H, A .
The about box shows the version, as something like
Version: 1.16.2

Click 'OK' or close the about box to continue.
# I updated jOverseer but it no longer works.
If you get a dialog window complaining about an unsupported java version and a number like 51 or 52. You have an old version of java which is no longer receiving security updates. Install the latest version of java for your computer from http://java.com . JOverseer should then work ok.

# Where is jOverseer Installed?
In windows, it is typically installed in
C:\Program Files (x86)\JOverseer\

# Where does jOverseer store information?
Preferences are stored in the registry on windows:
 \HKEY_CURRENT_USER\SOFTWARE\JavaSoft\Prefs\org\joverseer

# jOverseer isn't checking for the latest version.
jOverseer updating is controlled by the preferences, which you can see from the Menu Tools->Preferences and the 'Updates' tab.

If the Preference is not set to check for a new version, then it won't check!

JOverseer only checks for updates at startup, and will wait 2 weeks before checking again.
Sometimes you may want to force an update.
1. Starting jOverseer with the -U option which should reset the 'last checked' time and check for an update.
2. Edit the registry and remove the last time stamp:
 \HKEY_CURRENT_USER\SOFTWARE\JavaSoft\Prefs\org\joverseer\ui\last/Version/Check/Date
(yes - the slashes are in the key name!)
3. Close jOverseer and run
  jOverseerUpdater.exe
which will unconditionally download the latest update.

If none of those work, then check that the RSS feed has published the latest, and that the preferences are set to the correct RSS feed.
The main feed is
http://www.middleearthgames.com/software/joverseer/feed.xml

