#  Practical-4: Alarm Application using Foreground Service (Kotlin)

##  AIM
Create an Android application that sets alarms using **Service** and **BroadcastReceiver**, and triggers a **Foreground Service** when the alarm goes off.

---

##  DESCRIPTION
This Android app lets users set an alarm at a chosen time.  
When the alarm time is reached, a Foreground Service starts and:

-  Displays a **high-priority notification**
-  Plays a **looping alarm sound** using `MediaPlayer`
-  Stays active until manually cancelled

This project demonstrates working with:

- `AlarmManager`
- `BroadcastReceiver`
- `Foreground Service`
- Runtime permissions
- `NotificationChannel`
- `MediaPlayer`

---

## FEATURES / WHAT YOU CAN DO
1. Tap **Create Alarm** → Choose time from TimePicker  
2. The selected time is displayed as confirmation  
3. Tap **Cancel Alarm** → Stops alarm sound + cancels scheduled alarm  

---

##  HIGH-LEVEL FLOW

###  **MainActivity**
- Opens **TimePicker** dialog  
- Schedules exact alarms  
- Creates `PendingIntent` for future execution  
- Sends alarm intent to the BroadcastReceiver  

###  **AlarmBroadcastReceiver**
- Receives alarm time broadcast  
- Starts the Foreground Service using:
  - `startForegroundService()` on Android O+  
- Manages safe start/stop of the AlarmService  

###  **AlarmService**
- Runs as a **Foreground Service**
- Shows notification (NotificationChannel for Android O+)  
- Plays alarm tone in loop using `MediaPlayer`  
- Stops when alarm is cancelled  

---

##  PERMISSIONS REQUIRED
- `SCHEDULE_EXACT_ALARM` → For exact alarms (Android 12+)  
- `POST_NOTIFICATIONS` → For notifications (Android 13+)  
- `WAKE_LOCK` → Optional; keeps CPU active during alarm  

###  Notes:
- Android 12+ may require manual enabling of Exact Alarms in system settings  
- Android 13+ requires runtime notification permission  

---

##  OUTPUT
<img src="https://drive.google.com/uc?export=view&id=1d8zYQBaz45ZzzmMsv5TKtQoJsJnxHYOj" width="300" />

<br><br>

<img src="https://drive.google.com/uc?export=view&id=1ytV-dNUHRqRdU32oSQIezxF1QqodOV26" width="300" />

<br><br>

<img src="https://drive.google.com/uc?export=view&id=1tOIKlOhI0XX0pyK7lOIl8OFZfr2imGZ2" width="300" />



