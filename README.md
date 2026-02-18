# Projet Android : Formulaire et Récapitulatif

## Aperçu
Cette application Android permet de :

- Remplir un **formulaire** (Nom, Email, Téléphone, Adresse, Ville)  
- Afficher un **écran récapitulatif** avec les informations saisies  

**Compétences développées :**
- Layouts XML (`ScrollView`, `LinearLayout`)
- Champs de saisie (`EditText`) et boutons (`Button`)
- Intent explicite (`startActivity`, `putExtra`, `getStringExtra`)
- Navigation entre écrans (`finish()`)
- Validation basique des champs

---

## Étape 1 : Interface du Formulaire

**Fichier : `res/layout/activity_main.xml`**

```xml
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="20dp"
    android:background="#F2F2F2">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Nom et Prénom"
            android:textStyle="bold"
            android:textSize="16sp"
            android:layout_marginBottom="6dp"/>
        <EditText
            android:id="@+id/nom"
            android:layout_width="match_parent"
            android:layout_height="48dp"
            android:hint="Ex : MOKDAD Wissal"
            android:inputType="textPersonName"
            android:background="@drawable/edittext_background"
            android:paddingStart="12dp"
            android:paddingEnd="12dp"
            android:layout_marginBottom="14dp"/>

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Email"
            android:textStyle="bold"
            android:textSize="16sp"
            android:layout_marginBottom="6dp"/>
        <EditText
            android:id="@+id/email"
            android:layout_width="match_parent"
            android:layout_height="48dp"
            android:hint="Ex : wissal@gmail.com"
            android:inputType="textEmailAddress"
            android:background="@drawable/edittext_background"
            android:paddingStart="12dp"
            android:paddingEnd="12dp"
            android:layout_marginBottom="14dp"/>

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Téléphone"
            android:textStyle="bold"
            android:textSize="16sp"
            android:layout_marginBottom="6dp"/>
        <EditText
            android:id="@+id/phone"
            android:layout_width="match_parent"
            android:layout_height="48dp"
            android:hint="Ex : +2125464457565"
            android:inputType="phone"
            android:background="@drawable/edittext_background"
            android:paddingStart="12dp"
            android:paddingEnd="12dp"
            android:layout_marginBottom="14dp"/>

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Adresse"
            android:textStyle="bold"
            android:textSize="16sp"
            android:layout_marginBottom="6dp"/>
        <EditText
            android:id="@+id/adresse"
            android:layout_width="match_parent"
            android:layout_height="48dp"
            android:hint="Ex : 29, Hay mabrouka ..."
            android:inputType="textPostalAddress"
            android:background="@drawable/edittext_background"
            android:paddingStart="12dp"
            android:paddingEnd="12dp"
            android:layout_marginBottom="14dp"/>

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Ville"
            android:textStyle="bold"
            android:textSize="16sp"
            android:layout_marginBottom="6dp"/>
        <EditText
            android:id="@+id/ville"
            android:layout_width="match_parent"
            android:layout_height="48dp"
            android:hint="Ex : Agadir"
            android:inputType="textCapWords"
            android:background="@drawable/edittext_background"
            android:paddingStart="12dp"
            android:paddingEnd="12dp"
            android:layout_marginBottom="20dp"/>

        <Button
            android:id="@+id/btnEnvoyer"
            android:layout_width="match_parent"
            android:layout_height="50dp"
            android:text="Envoyer"
            android:textColor="#FFFFFF"
            android:backgroundTint="#BEE91E63"
            android:layout_marginTop="8dp"
            android:layout_marginBottom="20dp"/>
    </LinearLayout>
</ScrollView>
 ```

### EditText utilise un drawable pour avoir un fond stylisé.

## Étape 2 : Drawable pour les champs

**Fichier : `res/drawable/edittext_background.xml`**

Ce drawable sert à styliser les champs `EditText` avec un fond blanc, un contour gris clair et des coins arrondis.

```xml
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="rectangle">
    <solid android:color="#FFFFFF"/>
    <stroke
        android:width="1dp"
        android:color="#CCCCCC"/>
    <corners android:radius="8dp"/>
    <padding
        android:left="4dp"
        android:top="4dp"
        android:right="4dp"
        android:bottom="4dp"/>
</shape>
 ```
## Étape 3 : Interface du récapitulatif (res/layout/activity_screen2.xml)

<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="20dp"
    android:orientation="vertical">

    <TextView
        android:id="@+id/titre"
        android:text="Récapitulatif"
        android:textStyle="bold"
        android:textSize="22sp"
        android:layout_marginBottom="16dp"/>

    <TextView
        android:id="@+id/recap"
        android:textSize="16sp"
        android:lineSpacingExtra="4dp"/>

    <Button
        android:id="@+id/btnRetour"
        android:text="Retour"
        android:layout_marginTop="20dp"/>
</LinearLayout>

## Étape 4 : Code de l’écran Formulaire (MainActivity.java)

package com.example.lab3;

import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private EditText nom, email, phone, adresse, ville;
    private Button btnEnvoyer;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        nom = findViewById(R.id.nom);
        email = findViewById(R.id.email);
        phone = findViewById(R.id.phone);
        adresse = findViewById(R.id.adresse);
        ville = findViewById(R.id.ville);
        btnEnvoyer = findViewById(R.id.btnEnvoyer);

        btnEnvoyer.setOnClickListener(v -> {
            String sNom = nom.getText().toString().trim();
            String sEmail = email.getText().toString().trim();
            String sPhone = phone.getText().toString().trim();
            String sAdresse = adresse.getText().toString().trim();
            String sVille = ville.getText().toString().trim();

            if (sNom.isEmpty() || sEmail.isEmpty()) {
                Toast.makeText(this, "Nom et Email sont obligatoires.", Toast.LENGTH_SHORT).show();
                return;
            }

            Intent intent = new Intent(MainActivity.this, Screen2Activity.class);
            intent.putExtra("nom", sNom);
            intent.putExtra("email", sEmail);
            intent.putExtra("phone", sPhone);
            intent.putExtra("adresse", sAdresse);
            intent.putExtra("ville", sVille);
            startActivity(intent);
        });
    }
}

## Étape 5 : Code du récapitulatif (Screen2Activity.java)

package com.example.lab3;

import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class Screen2Activity extends AppCompatActivity {

    private TextView recap;
    private Button btnRetour;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_screen2);

        recap = findViewById(R.id.recap);
        btnRetour = findViewById(R.id.btnRetour);

        Intent intent = getIntent();
        String nom = intent.getStringExtra("nom");
        String email = intent.getStringExtra("email");
        String phone = intent.getStringExtra("phone");
        String adresse = intent.getStringExtra("adresse");
        String ville = intent.getStringExtra("ville");

        String resume = "Nom : " + safe(nom) +
                        "\nEmail : " + safe(email) +
                        "\nTéléphone : " + safe(phone) +
                        "\nAdresse : " + safe(adresse) +
                        "\nVille : " + safe(ville);

        recap.setText(resume);

        btnRetour.setOnClickListener(v -> finish());
    }

    private String safe(String s) {
        return (s == null || s.trim().isEmpty()) ? "—" : s.trim();
    }
}

## Étape 6 : Déclaration des activités (AndroidManifest.xml)

<application
    ...>

    <activity android:name=".MainActivity">
        <intent-filter>
            <action android:name="android.intent.action.MAIN"/>
            <category android:name="android.intent.category.LAUNCHER"/>
        </intent-filter>
    </activity>

    <activity android:name=".Screen2Activity"/>
</application>

## LES CAPTURES

![](https://github.com/user-attachments/assets/43211d87-fc91-4229-ae28-28df936d2fde)
![](https://github.com/user-attachments/assets/df14788f-0830-4ef2-9edd-1bd42cc430ed)
