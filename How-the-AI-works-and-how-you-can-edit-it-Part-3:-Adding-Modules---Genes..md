# How giving new modules to the AI works.
```
       void Awake() {
            // TODO : make a constructor for this (external class)
            AddScript("AI.Traits.Sensors.EyeVision", "Sensors");
            AddScript("AI.Traits.Needs.NormalHunger", "Needs");
            busy = false;
        }
```
To get started we need to understanding how the script exists in it's assembly neighborhood (part 1 map).  
these 2 things:  

"AI.Traits.Sensors.EyeV ision", "Sensors"  
"AI.Traits.Needs.NormalHunger", "Needs"  

these work like the script addresses inside the project. The bigger string refers to the actual addresses and the next string refers to the assembly reference it is inside of. these details can be noted at the begging of the AddScript function: "AddScript(String scriptName, String assembly)".  

```
private void AddScript(String scriptName, String assembly) {
            Type newScriptType = Type.GetType(scriptName + "," + assembly, false, false);
            //check if exist
            if (newScriptType == null)
            {
                Debug.Log(scriptName + " is fucked up.");
            }
            if (newScriptType != null && gameObject.GetComponent(newScriptType.Name) == null) {
                //Eyes rule exception
                //this will pop out the eyes, lol.
                if (scriptName == "AI.Traits.Sensors.EyeVision") {
                    eyesDirector = new GameObject();
                    eyesDirector.name = "eyesDirector";
                    eyesDirector.AddComponent(newScriptType);
                    eyesDirector.transform.parent = gameObject.transform;
                    eyesDirector.transform.localPosition = new Vector3(0, -0.5f, 0.6f);
                } else {
                    gameObject.AddComponent(Type.GetType(scriptName + "," + assembly, false, false));
                }
            } else {
                Debug.Log(scriptName + " Already exist and will not be added.");
            }

            // ReSharper disable once PossibleNullReferenceException
            if (newScriptType.GetInterface("ISensor", true) == typeof(ISensor)) {
                if (scriptName == "AI.Traits.Sensors.EyeVision")
                {
                    offWorldSensorComponent.Add(eyesDirector.GetComponent(newScriptType), 1);
                    UpdateSensorDatabase(eyesDirector.GetComponent<ISensor>());
                } else {
                    UpdateSensorsDatabase();
                }
            } else if (newScriptType.GetInterface("INeeds", true) == typeof(INeeds)) {
                if (!needsComponentsList.Contains(gameObject.GetComponent(newScriptType))) {
                    needsComponentsList.Add(gameObject.GetComponent(newScriptType));
                    UpdateNeedsList();
                }
            }
        }
```

The script is being inserted as an variable of the type: "Type". (line 2). This code ilustrates the handling of each script. The default behavior is to add the script (monobehaviour) to the gameObject component list:  
```
                    gameObject.AddComponent(Type.GetType(scriptName + "," + assembly, false, false));
```
but if necesseray it's also possible to create other types of custom behavior (like poping the eyes out to a child object):
```
                    if (scriptName == "AI.Traits.Sensors.EyeVision") {
                    eyesDirector = new GameObject();
                    eyesDirector.name = "eyesDirector";
                    eyesDirector.AddComponent(newScriptType);
                    eyesDirector.transform.parent = gameObject.transform;
                    eyesDirector.transform.localPosition = new Vector3(0, -0.5f, 0.6f);
```
Once that is done and out of way, it's time to keep a control list of the modules the AI have in use.
```
 if (newScriptType.GetInterface("ISensor", true) == typeof(ISensor)) {
                if (scriptName == "AI.Traits.Sensors.EyeVision")
                {
                    offWorldSensorComponent.Add(eyesDirector.GetComponent(newScriptType), 1);
                    UpdateSensorDatabase(eyesDirector.GetComponent<ISensor>());
                } else {
                    UpdateSensorsDatabase();
                }
            } else if (newScriptType.GetInterface("INeeds", true) == typeof(INeeds)) {
                if (!needsComponentsList.Contains(gameObject.GetComponent(newScriptType))) {
                    needsComponentsList.Add(gameObject.GetComponent(newScriptType));
                    UpdateNeedsList();
                }
            }
```
There are severay ways of doing that. I kept the script control linked with the interface type and state (like "offWorldSensorComponent" for child objects).  

# How creating new modules to the AI works.

To create a new module it will be necessary to initialize the module using the already made structure on the Awake function or making a new way for the Actorcontroller recive what modules it should use (like a preset xml configuration file or something). After the module is initialized with it's actual adress and assembly reference it's time to filter it out if necessary. If the cenario requires new interface types or child/parent objects there will be the need of changing the filtering code to adpat to the situation.  

in a nutshell:

to add new modules/scripts/genes:  
```
AddScript("Your script adress", "your script assembly reference");
```
to adapt new interfaces or behaviours:  
```
 edit the AddScript function to match the correct specifications
```