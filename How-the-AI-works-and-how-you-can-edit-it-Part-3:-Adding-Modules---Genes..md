todo:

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