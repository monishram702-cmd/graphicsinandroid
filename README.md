
# Ex.No:7 Design an application that draws basic graphical primitives on the screen.


## AIM:

To create and design an android application that draws basic graphical primitives on the screen using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as “graphical″ and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Draw basic object details give in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:

### Program to create and design an android application that draws basic graphical primitives on the screen.
### Developed by: Monish . R
### Registeration Number : 212225230185
## MainActivity.java
```
package com.example.androidprimitivies;

import android.graphics.Bitmap;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.os.Bundle;
import android.widget.ImageView;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        ImageView imageView = findViewById(R.id.imageView);

        Bitmap bitmap = Bitmap.createBitmap(
                1080,
                1920,
                Bitmap.Config.ARGB_8888
        );

        Canvas canvas = new Canvas(bitmap);

       
        canvas.drawColor(Color.parseColor("#FFF8F8"));

 
        Paint textPaint = new Paint();
        textPaint.setAntiAlias(true);
        textPaint.setColor(Color.BLACK);
        textPaint.setTextSize(60);
        textPaint.setTextAlign(Paint.Align.CENTER);

  
        Paint shapePaint = new Paint();
        shapePaint.setAntiAlias(true);
        shapePaint.setColor(Color.GREEN);

       
        canvas.drawCircle(300, 450, 180, shapePaint);
        canvas.drawText("Circle", 300, 700, textPaint);

    
        canvas.drawRect(600, 300, 900, 650, shapePaint);
        canvas.drawText("Rectangle", 750, 800, textPaint);

   
        canvas.drawRect(150, 1000, 500, 1350, shapePaint);
        canvas.drawText("Square", 325, 1450, textPaint);

   
        shapePaint.setStrokeWidth(10);
        canvas.drawLine(740, 1000, 740, 1350, shapePaint);
        canvas.drawText("Line", 740, 1450, textPaint);

       
        imageView.setImageBitmap(bitmap);
    }
}
```
## activity_main.xml

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="EXP-07 Android graphical primitives"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintBottom_toTopOf="@+id/imageView"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:scaleType="center"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.499"
        tools:srcCompat="@tools:sample/avatars" />
</androidx.constraintlayout.widget.ConstraintLayout>
```
## OUTPUT

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/84718432-19a7-4e30-8d9e-c0febfbaa089" />



<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4955eb4e-23bc-4fe7-b5b4-bb8fadf22f83" />


## RESULT
Thus a Simple Android Application to create and design an android application that draws basic graphical primitives on the screen using Android Studio is developed and executed successfully.
