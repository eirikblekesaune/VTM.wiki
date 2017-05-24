```supercollider
// add a new midi device
MKtl.find(\midi);
// copy from Post window, and execute ..
MKtl('give it a name', '???');
MKtl('give it a name').explore;
MKtl('give it a name').createDescriptionFile;
MKtlDesc.openFolder
```
folder stuff
```supercollider
MKtlDesc.addFolder
MKtlDesc.userFolder
MKtlDesc.defaultFolder
```
other things to remember
```supercollider
MKtl.find
MKtlDesc.addFolder("C:\\Users\\na\\AppData\\Local\\SuperCollider\\Extensions\\ignore\\VTMSketches");
MKtl('yesyes', "teensy-midi");
MKtl('yesyes' ).trace
MKtl('yesyes' ).gui
MKtl('yesyes' ).device.midiKeyToElemDict.postcs
MKtl('yesyes' ).device.responders
```

