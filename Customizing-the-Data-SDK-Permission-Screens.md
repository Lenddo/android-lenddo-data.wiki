## Customizing the Data SDK Permission Screens

As of Android Marshmallow a new permission model was introduced by Google. The Lenddo DataSDK requires approval of some permissions in order to gather mobile data in the background. Lenddo provided detailed permission screens that explain why these permissions are required and how it is being used. It is also possible to customize these permission screens to match the theme and style of the customers Android application.

These are the following permissions that are being requested:
 
 - SMS *(Manifest.permission.READ_SMS)*
 - Phone *(Manifest.permission.READ_PHONE_STATE)*
 - Calendar *(Manifest.permission.READ_CALENDAR)*
 - Contacts *(Manifest.permission.READ_CONTACTS)*
 - Location *(Manifest.permission.ACCESS_FINE_LOCATION)*


### Configuring the Custom Permission Screens

One can enable the custom permission screen by setting the ClientOptions object in your Application class.

```java
	ClientOptions clientOptions = new ClientOptions();
	
	// Set the custom Permission screen layouts
	clientOptions.setCustomMPermissionLayout(
		R.layout.custom_permissionintro,
		R.layout.custom_permissionrationale,
		R.layout.custom_permissionfeedback,
		R.layout.custom_permissionthankyou);
	
	// Configure the custom permission's background theme color
	clientOptions.setThemeColor("#d61f64");
```

## Customizing the Layouts

The permission screen's fragments are as follows:
 
 - Introduction Screen *(custom_permissionintro.xml)*
 - Explanation Screen *(custom_permissionrationale.xml)*
 - Feedback Screen *(custom_permissionfeedback.xml)*
 - Thank You Screen *(custom_permissionthankyou.xml)*

###Introduction Screen (custom_permissionintro.xml)

The Introduction screen is the first screen that greets the user and informs the user that Android permissions are required in order for the DataSDK to gather data. The introduction screen has two buttons, a Cancel and Continue button, that controls the flow of operation.

While it is possible to change the caption of the buttons, it is mandatory to have the two buttons with the following android id:

* Cancel button (android:id="@+id/btn_perm_intro_cancel)
* Continue button (android:id="@+id/btn_perm_intro_continue)

The Cancel button will exit the permission screen and will trigger the OnDataSendingError Callback with status code 100, while the continue button will proceed to the Explanation Screen that will list down the required permissions that must be granted.

![permission_intro](https://cloud.githubusercontent.com/assets/950812/23344778/6857c8de-fcbd-11e6-9577-c5f60b1029bc.png)

###Explanation Screen (custom_permissionrationale.xml)

The Explanation screen will list the required permissions that the data sdk requires. It also has two mandatory buttons that is needed to be in the layout xml, the Cancel and Continue buttons.

* Cancel button (android:id="@+id/btn_perm_rationale_cancel)
* Continue button (android:id="@+id/btn_perm_rationale_continue)

The Cancel button will exit the explanation screen and will load the permission feedback screen. Pressing Continue will display the permission request popups. The permission request popups are native to the Android System and can not be customized.

The list of 5 permissions that are  mentioned above are detailed in this screen and it is required to be present in this layout xml. Each permission detail is written in a straightforward manner using a LinearLayout that groups the view contents of each detailed explanation. The LinearLayout may contain an icon and a caption.

The following LinearLayout viewgroups **must** be present in the custom layout.

* android:id="@+id/grp_permission_sms"
* android:id="@+id/grp_permission_phone"
* android:id="@+id/grp_permission_calendar"
* android:id="@+id/grp_permission_contacts"
* android:id="@+id/grp_permission_location"

![permission_explanation](https://cloud.githubusercontent.com/assets/950812/23344780/73188d1c-fcbd-11e6-84a6-ddf2633a9e46.png)

###Feedback Screen (custom_permissionintro.xml)

The Feedback screen contains a survey that is gathered by the DataSDK to understand why the user cancelled the permission explanation screen. It is important to keep the survey text and ordering as this is being collected and analyzed by Lenddo.

The feedback screen also has two buttons, a Back and Continue button, that controls the flow of operation. While it is possible to change the caption of the buttons, it is mandatory to have the two buttons with the following android id:

* Back button (android:id="@+id/btn_perm_feedback_back)
* Continue button (android:id="@+id/btn_perm_feedback_continue)

The Back button will return the user to permission explanation scrren , while the continue button will send the answer to the survey to Lenddo.

![permission_feedback](https://cloud.githubusercontent.com/assets/950812/23344779/6ea805aa-fcbd-11e6-9e92-9a84f03488ed.png)

###Thank You Screen (custom_permissionthankyou.xml)

This final screen is only displayed when the single-page survey is submitted in the Feedback screen. A mandatory Done button is required for this screen.

* Done button (android:id="@+id/btn_perm_ty_done")

![permisssion_thankyou](https://cloud.githubusercontent.com/assets/950812/23344782/796aca72-fcbd-11e6-8923-bc4d680d2afd.png)

 