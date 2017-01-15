We have added support for querying and manipulating alarms within the CyanogenMod DeskClock application from the CM Platform SDK.

See the [CyanogenModAlarmClock](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html) class for documentation about the alarm clock functionality.

## Creating a New Alarm

First, your application must first declare the [set alarm permission](http://developer.android.com/reference/android/Manifest.permission.html#SET_ALARM) in AndroidManifest.xml:

```xml
<uses-permission android:name="android.permission.SET_ALARM" />
```

To create a new alarm, call [createIntent(context)](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html#createAlarmIntent(android.content.Context)) to construct an Intent with the [set alarm action](http://developer.android.com/reference/android/provider/AlarmClock.html#ACTION_SET_ALARM). Then, specify the time and other options following the instructions for the extras referenced in the [set alarm action](http://developer.android.com/reference/android/provider/AlarmClock.html#ACTION_SET_ALARM). This Intent is guaranteed to be delivered to the system Clock application.

```java
Intent intent = CyanogenModAlarmClock.createAlarmIntent(CMAlarmClockTest.this);
intent.putExtra(AlarmClock.EXTRA_HOUR, 13);
intent.putExtra(AlarmClock.EXTRA_MINUTES, 35);
intent.putExtra(AlarmClock.EXTRA_MESSAGE, "Test from third party!");
intent.putExtra(AlarmClock.EXTRA_SKIP_UI, true);
startActivityForResult(intent, 0);
```

## Query existing alarms

First, your application must first declare the [read alarms permission](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html#READ_ALARMS_PERMISSION) in AndroidManifest.xml:

```xml
<uses-permission android:name="cyanogenmod.alarmclock.READ_ALARMS" />
```

Then, you can query the alarms ContentProvider directly by referencing the URIs and database contract contained in [ClockContract](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/ClockContract.html).

For example, to query all alarms and dump them to a log, you can query like this:

```java
private static final String[] ALARM_QUERY_COLUMNS = {
    ClockContract.AlarmsColumns._ID,
    ClockContract.AlarmsColumns.LABEL,
    ClockContract.AlarmsColumns.VIBRATE,
    ClockContract.AlarmsColumns.RINGTONE,
    ClockContract.AlarmsColumns.INCREASING_VOLUME,
    ClockContract.AlarmsColumns.PROFILE,
    ClockContract.AlarmsColumns.ENABLED
};

Uri clockUri = ClockContract.AlarmsColumns.CONTENT_URI;
Cursor allAlarms = getContentResolver().query(clockUri,
        ALARM_QUERY_COLUMNS, null, null, null);
Log.d(TAG, "All alarms: " + DatabaseUtils.dumpCursorToString(allAlarms));
if (allAlarms != null && !allAlarms.isClosed()) {
   allAlarms.close();
}
```

## Enabling or Disabling Existing Alarms

First, your application must first declare the [modify alarms permission](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html#MODIFY_ALARMS_PERMISSION) in AndroidManifest.xml:

```xml
<uses-permission android:name="cyanogenmod.alarmclock.MODIFY_ALARMS" />
```

To set an alarm to enabled or disabled, just construct an Intent with the appropriate extras from [CyanogenModAlarmClock](https://cyanogenmod.github.io/cm_platform_sdk/reference/cyanogenmod/alarmclock/CyanogenModAlarmClock.html) to specify the id and desired state. You can retrieve the rows containing alarms and their IDs by querying the ClockProvider as specified above. By calling startActivity with this Intent, the Clock application will perform the modification for you, as long as you hold the MODIFY_ALARMS permission.

```java
Intent intent = new Intent(CyanogenModAlarmClock.ACTION_SET_ALARM_ENABLED);
intent.putExtra(CyanogenModAlarmClock.EXTRA_ALARM_ID, alarmId);
intent.putExtra(CyanogenModAlarmClock.EXTRA_ENABLED, true);
startActivity(intent);
```