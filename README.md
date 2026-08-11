# Practical 2 – Activity Life Cycle and Basic UI

## Aim

Create an Android application to demonstrate the **Activity Life Cycle** and **Basic UI** components using `TextView`, `Toast`, `Snackbar`, and `Logcat`.

---

## Practical Description

This Android application demonstrates the basic concepts of Android Activity development and the Activity Life Cycle.

The application displays **"Hello World"** in a `TextView` positioned at the center of the Activity screen. The Activity layout has a **yellow background**.

The `TextView` is configured with the following properties:

* **Text:** `Hello World`
* **Text Color:** Holo Blue Bright
* **Text Size:** `27sp`
* **Text Style:** Bold and Italic
* **Layout:** Centered in the Activity
* **Background Color:** Yellow
* **TextView ID:** Generated ID

The application also demonstrates the Activity Life Cycle methods using:

* **Log messages** displayed in Logcat
* **Toast messages**
* **Snackbar messages**

---

## Objectives

The main objectives of this practical are:

1. To understand the basic structure of an Android application.
2. To study the `TextView` and its properties.
3. To display text at the center of an Activity.
4. To understand Android built-in color resources.
5. To understand `ConstraintLayout` properties.
6. To generate and use an ID for a `TextView`.
7. To understand the Android Activity Life Cycle.
8. To display Activity Life Cycle methods in Logcat.
9. To display Toast messages.
10. To display Snackbar messages.

---

## UI Design

The application contains a simple user interface with a yellow background and a centered `TextView`.

### TextView Properties

```xml
<TextView
    android:id="@+id/textView"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Hello World"
    android:textColor="@android:color/holo_blue_bright"
    android:textSize="27sp"
    android:textStyle="bold|italic" />
```

### Layout Background

The Activity layout uses a yellow background:

```xml
android:background="#FFFF00"
```

---

## Activity Life Cycle

An Android Activity has several important life cycle methods. These methods are called by the Android system as the Activity changes between different states.

The main Activity Life Cycle methods demonstrated in this practical are:

### 1. `onCreate()`

Called when the Activity is first created.

It is generally used to initialize the Activity, set the layout, initialize views, and perform initial setup.

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    Log.d("ActivityLifecycle", "onCreate called");
}
```

### 2. `onStart()`

Called when the Activity becomes visible to the user.

```java
@Override
protected void onStart() {
    super.onStart();
    Log.d("ActivityLifecycle", "onStart called");
}
```

### 3. `onResume()`

Called when the Activity starts interacting with the user.

```java
@Override
protected void onResume() {
    super.onResume();
    Log.d("ActivityLifecycle", "onResume called");
}
```

### 4. `onPause()`

Called when the Activity is partially obscured or is about to lose focus.

```java
@Override
protected void onPause() {
    super.onPause();
    Log.d("ActivityLifecycle", "onPause called");
}
```

### 5. `onStop()`

Called when the Activity is no longer visible to the user.

```java
@Override
protected void onStop() {
    super.onStop();
    Log.d("ActivityLifecycle", "onStop called");
}
```

### 6. `onRestart()`

Called when a stopped Activity is about to be started again.

```java
@Override
protected void onRestart() {
    super.onRestart();
    Log.d("ActivityLifecycle", "onRestart called");
}
```

### 7. `onDestroy()`

Called before the Activity is destroyed.

```java
@Override
protected void onDestroy() {
    super.onDestroy();
    Log.d("ActivityLifecycle", "onDestroy called");
}
```

---

## Activity Life Cycle Flow

The basic Activity Life Cycle can be represented as:

```text
        onCreate()
             |
             v
         onStart()
             |
             v
         onResume()
             |
             v
       Activity Running
             |
             v
         onPause()
             |
             v
         onStop()
             |
       +-----+-----+
       |           |
       v           v
  onRestart()   onDestroy()
       |
       v
    onStart()
```

---

## Log Message in Logcat

`Log` is used to print messages in Android Studio's **Logcat** window.

For this practical, every Activity Life Cycle method is logged.

Example:

```java
Log.d("ActivityLifecycle", "onCreate called");
Log.d("ActivityLifecycle", "onStart called");
Log.d("ActivityLifecycle", "onResume called");
Log.d("ActivityLifecycle", "onPause called");
Log.d("ActivityLifecycle", "onStop called");
Log.d("ActivityLifecycle", "onRestart called");
Log.d("ActivityLifecycle", "onDestroy called");
```

### Expected Logcat Output

```text
D/ActivityLifecycle: onCreate called
D/ActivityLifecycle: onStart called
D/ActivityLifecycle: onResume called
```

When the Activity is paused or stopped, corresponding messages are displayed:

```text
D/ActivityLifecycle: onPause called
D/ActivityLifecycle: onStop called
```

When the Activity is started again:

```text
D/ActivityLifecycle: onRestart called
D/ActivityLifecycle: onStart called
D/ActivityLifecycle: onResume called
```

### Logcat Screenshot

Add your Logcat screenshot here:

```text
![Logcat Output](screenshots/logcat.png)
```

---

## Toast Message

A **Toast** is a small popup message that provides simple feedback to the user.

Example:

```java
Toast.makeText(
        MainActivity.this,
        "Activity Created",
        Toast.LENGTH_SHORT
).show();
```

A Toast message can be used to notify the user when an Activity Life Cycle event occurs.

### Toast Screenshot

Add your Toast screenshot here:

```text
![Toast Message](screenshots/toast.png)
```

---

## Snackbar Message

A **Snackbar** provides brief feedback at the bottom of the screen and can also provide an optional action.

Example:

```java
Snackbar.make(
        findViewById(android.R.id.content),
        "Activity is running",
        Snackbar.LENGTH_SHORT
).show();
```

### Snackbar Screenshot

Add your Snackbar screenshot here:

```text
![Snackbar Message](screenshots/snackbar.png)
```

---

## Application Output

The application displays:

```text
+--------------------------------+
|                                |
|                                |
|                                |
|          Hello World           |
|                                |
|                                |
|                                |
+--------------------------------+
```

The background of the Activity is **yellow**, while the `Hello World` text is **Holo Blue Bright**, **27sp**, **bold**, and **italic**.

### Main Screen

Add your application screenshot here:

```text
![Main Activity](screenshots/main-screen.png)
```

---

## Technologies Used

* **Android Studio**
* **Android SDK**
* **Java / Kotlin**
* **XML**
* **ConstraintLayout**
* **TextView**
* **Toast**
* **Snackbar**
* **Logcat**

---

## Android Concepts Studied

This practical covers the following Android concepts:

### TextView

`TextView` is an Android UI component used to display text to the user.

Properties demonstrated:

```text
android:text
android:textColor
android:textSize
android:textStyle
android:id
android:layout_width
android:layout_height
```

### ConstraintLayout

`ConstraintLayout` is used to create flexible Android user interfaces by defining relationships between UI components.

### Android Built-in Resources

The application uses the Android built-in Holo Blue color resource:

```xml
@android:color/holo_blue_bright
```

### Generated ID

The `TextView` is assigned an ID so that it can be accessed from Java/Kotlin code:

```xml
android:id="@+id/textView"
```

### Toast

Used for displaying short messages to the user.

### Snackbar

Used for displaying brief feedback at the bottom of the screen.

### Logcat

Used to monitor application logs and observe Activity Life Cycle events.

---

## Learning Outcomes

After completing this practical, we understand:

* How to create a basic Android Activity.
* How to design a simple UI using XML.
* How to use and customize a `TextView`.
* How to set text color, size, and style.
* How to use Android built-in resources.
* How to generate an ID for a UI component.
* How `ConstraintLayout` is used for UI positioning.
* How the Android Activity Life Cycle works.
* How to use `onCreate()`, `onStart()`, `onResume()`, `onPause()`, `onStop()`, `onRestart()`, and `onDestroy()`.
* How to display messages using Toast.
* How to display messages using Snackbar.
* How to monitor Activity Life Cycle events using Logcat.

---

## Conclusion

The practical successfully demonstrates the **Android Activity Life Cycle** and **Basic UI components**. A `TextView` displaying **Hello World** is positioned at the center of a yellow Activity layout with the required text properties.

The Activity Life Cycle methods are monitored using **Logcat**, while **Toast** and **Snackbar** messages provide feedback to the user. This practical provides a basic understanding of Android UI development and Activity Life Cycle management.

---

## References

* [Android TextView Documentation](https://developer.android.com/guide/topics/ui/look-and-feel/autosizing-textview)
* [Android Activity Life Cycle](https://developer.android.com/guide/components/activities/activity-lifecycle)
* [Android Logcat](https://developer.android.com/studio/debug/am-logcat)
* [Android Toast Messages](https://developer.android.com/guide/topics/ui/notifiers/toasts)
* [Android Snackbar](https://developer.android.com/training/snackbar/showing)

---

## Repository

This practical is implemented as an Android Studio project.

**GitHub Repository:**
https://github.com/Dhruvi-patel05/25012022005_practical-2-2
