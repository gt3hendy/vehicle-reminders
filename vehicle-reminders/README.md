# Vehicle Reminders

An Android app that stores your vehicles and reminds you one month before each date.

Per vehicle: car name, registration number, original registration number, MOT date,
road tax date, insurance date, and next service date and mileage.
Everything is stored on your phone only.

## Get the APK (no Android Studio needed)

1. Create a free account at github.com and make a new repository (private is fine).
2. Upload the contents of this folder to it. The file `.github/workflows/build-apk.yml`
   must end up at exactly that path. If the upload skips it because the folder name starts
   with a dot, choose Add file > Create new file, type `.github/workflows/build-apk.yml`
   as the name, and paste in the contents.
3. Open the Actions tab. The "Build APK" run starts by itself (or choose Build APK > Run workflow).
   It takes about 5 minutes.
4. When it shows a green tick, open the run and download `vehicle-reminders-apk` from Artifacts.
   Unzip it to get `app-debug.apk`.
5. Copy the APK to your phone and open it. Android will ask you to allow installing from
   that source (Install unknown apps). Allow it, then install.
6. Open the app, tap Add vehicle, and allow notifications when asked.
   Use "Send a test notification" at the bottom of the screen to check they work.

## Notes

- If a date is already less than a month away when you save it, you get a reminder
  the next morning at 9am instead.
- Reminders go off at 9am, one month before the date. They survive a phone restart.
- Editing a vehicle replaces its old reminders with new ones.
- If your phone is aggressive about battery saving (Samsung, Xiaomi, OnePlus), set the app
  to "Unrestricted" battery use so reminders are not delayed.
- Uninstalling the app deletes its data.
