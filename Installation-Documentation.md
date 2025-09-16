### Step 1 - Install XCode & the simulators
Once XCode is downloaded, please ensure the iPhone & the Apple Watch simulators are also downloaded. 

### Step 2 - Fork or clone the Github repo
Make sure the code is downloaded on your machine and can be opened through XCode. 

### Step 3 - Installing Packages Dependencies
If the following dependencies were not downloaded, please do so in XCode:
- TimerKit & TranscriptionKit (can be found on Apple's Dev Tutorials: [download link](https://docs-assets.developer.apple.com/published/0ff7da4e712c03c6661be6808c8adadd/TranscribingSpeechToText.zip)
- firebase-ios-sdk: [link](https://github.com/firebase/firebase-ios-sdk) (Note we've been using v. 11.9.0)
- sfsymbolspicker: [link](https://github.com/alessiorubicini/SFSymbolsPickerForSwiftUI)

To download a package dependency, go to File > Add Package Dependencies... > Enter package URL or add local files. 

### Step 4 - Link Binary with libraries in the target
![Screenshot 2025-04-01 at 1 30 36 AM](https://github.com/user-attachments/assets/56279eef-a686-4ee6-98df-a32021eb178f)
Make sure all package dependencies are linked to the **GameFrameIOS** target.

### Step 5 - Build the code
Build the code once every step is completed successfully. The simulators should be running. 
** Everything has been tested on the simulators for IOS 18.2

### Make sure the Info.plist file looks similar to this: 
<img width="831" height="439" alt="Screenshot 2025-09-16 at 6 06 25 PM" src="https://github.com/user-attachments/assets/6aec5258-291f-444f-be63-dd2b3fe886ad" />
