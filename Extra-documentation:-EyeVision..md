# introduction

A note from the dev:  
EyeVision module is a nightmare. Making this module gave me nightmares and thus code is also nightmarish. I have no ideia if the module is wellmade or not, all that i know is that the EyeVision module it is in good order and working in a flawless state.

I would advice against using this module as learning material, Still i would also advice against making your own 3D-FOV-Sensor if you are not already an advanced to expect in unity and C#. 

# Scan and IsInSight functions.
```
 private void Scan() {
            objects.Clear();
            count = Physics.OverlapSphereNonAlloc(transform.position, viewDistance, collliders, layers, QueryTriggerInteraction.Collide);
            for (int i = 0; i < count; i++) {
                GameObject obj = collliders[i].gameObject;
                float objDistance = IsInSight(obj);
                if (objDistance >= 0) {
                    objects.Add(objDistance,obj);
                }
            }
        }
```
The Scan function job is to keep the "objects" list updated. The objects list has a <float, GameObject> Type Pair. After cleaning the objects list a function is called to detect objects that overlap the FOV geometry. Once that is done it's time to filter the visible objects from the not-visible objects using the IsInSight function.
```
private float IsInSight(GameObject obj) {
            Vector3 origin = transform.position;
            Vector3 dest = obj.transform.position;
            Vector3 direction = dest - origin;
            if (direction.y < 0 || direction.y > height) {
                return -1;
            }

            direction.y = 0;
            float deltaAngle = Vector3.Angle(direction, transform.forward);
            if (deltaAngle > viewAngle) {
                return -1;
            }

            origin.y += height / 2;
            dest.y = origin.y;
            // TODO : x-ray vision bad.
            if (Physics.Linecast(origin, dest, occlusionLayers)) {
                return -1;
            }
            
            return Vector3.Distance(origin, dest);
        }
```
this function can be explained by this [tutorial](https://youtu.be/znZXmmyBF-o).

# CreateWedgeMesh Function

This function creates the FOV 3d geometry. Unity meshes will not be covered by this wiki and it's flaged as a requirement for this base.

# The actual integrated detection.

This is the actual "Nightmare" of this module. the update method will call Scan() and proceed to filter out all possible cenarios about the detected Object. The Object in question must be identified, it sensor handeling the object also must be identified, the sensor must handle if the object will be kept in the communication network stream or not, the sensor must cleanup after itself in order to keep the stream in good order (deleting objects in the stream that are no longer handled by any sensor (that is right, that can be multiple sensors after all.) and it must have some redundancy and saffety mechanisms to avoid deleted objects to break the stream. The entire process is commented and it's "easy" to identify who is doing that. If you wish to modify the communication network there it's almost sure that you will need to modify this code as well.

```
 void Update()
        {
            //meshColor = new Color(FOVRed, FOVGreen, FOVBlue, FOVAlpha); //this will allow unity to change the color in real time
            if (databaseIsOnline)
            {
                
                scanTimer -= Time.deltaTime;
                if (scanTimer < 0)
                {
                    scanTimer += scanInterval;
                    Scan();
                }
                objectsCopy.Clear();
                // start of object sorting
                foreach (KeyValuePair<float, GameObject> detected in objects)
                {
                    //check if its sensor handled
                    if (!sensorManagedIndexedObjects.ContainsValue(detected.Value.GetInstanceID()))
                    {
                        //this sensor does not know this object but does anybody else do?
                        //check if its already handled globally
                        if (amountOfSensorsPickingUpEachObject.ContainsValue(detected.Value.GetInstanceID()))
                        {
                            //update distance start
                            //only update distances. //this is ugly as hell but should work.
                            controlListOfIndexesAndPackedObjects
                                .Values[
                                    amountOfSensorsPickingUpEachObject[
                                        amountOfSensorsPickingUpEachObject.IndexOfValue(
                                            detected.Value.GetInstanceID())]].Distance = detected.Key;
                            //packed object distance updated. //this is ugly as hell but should work.
                            indexesByDistance.Keys[
                                indexesByDistance.IndexOfValue(amountOfSensorsPickingUpEachObject.Keys[
                                    amountOfSensorsPickingUpEachObject.IndexOfValue(
                                        detected.Value.GetInstanceID())])] = detected.Key;
                            //update distance end.
                            //make it ALSO handled by this sensor.
                            sensorManagedIndexedObjects.Add(sensorManagedIndexedObjects.Keys[sensorManagedIndexedObjects.IndexOfValue(detected.Value.GetInstanceID())],detected.Value.GetInstanceID());
                            //add amount of sensors picking up this prick.
                            amountOfSensorsPickingUpEachObject[sensorManagedIndexedObjects.IndexOfValue(detected.Value.GetInstanceID())]++;
                        }
                        else //its a new object.
                        {
                            //any holes on the main control list?
                            if (missingIndexesControlList.Any())
                            {
                                //add to local managed
                                sensorManagedIndexedObjects.Add(missingIndexesControlList[0],detected.Value.GetInstanceID());
                                //add to sensor lists id and 1 since its really new.
                                amountOfSensorsPickingUpEachObject.Add(missingIndexesControlList[0],1);
                                //add to actual objects
                                DetectedObject detectedObject = new DetectedObject(1, detected.Key, detected.Value,
                                    missingIndexesControlList[0]);
                                controlListOfIndexesAndPackedObjects.Add(missingIndexesControlList[0], detectedObject); 
                                //create new index by distance
                                indexesByDistance.Add(detected.Key,missingIndexesControlList[0]);
                                //deleting entry from missing indexes!
                                missingIndexesControlList.RemoveAt(0);
                            }
                            else // its a new object but there are no missing indexes.
                            {
                                //case no new holes on list!
                                //create new object with next available index (index + 1)
                                DetectedObject detectedObject = new DetectedObject(1, detected.Key, detected.Value,
                                    controlListOfIndexesAndPackedObjects.Count + 1);
                                //add it to the list that actually keep the indexes:
                                controlListOfIndexesAndPackedObjects.Add(controlListOfIndexesAndPackedObjects.Count + 1,detectedObject);
                                //add to local managed !!!!(beware the count here is not +1 since the new entry changed the count!)!!!!
                                sensorManagedIndexedObjects.Add(controlListOfIndexesAndPackedObjects.Count,detected.Value.GetInstanceID());
                                //add to sensor lists id and 1 since its really new.
                                amountOfSensorsPickingUpEachObject.Add(controlListOfIndexesAndPackedObjects.Count,1);
                                //create new index by distance
                                indexesByDistance.Add(detected.Key,controlListOfIndexesAndPackedObjects.Count);
                            }
                        }
                    }
                    else // its an already know and managed object, just update the distances.
                    {
                        //update distance start
                        //only update distances. //this is ugly as hell but should work.
                        controlListOfIndexesAndPackedObjects.Values
                            [controlListOfIndexesAndPackedObjects.IndexOfKey(sensorManagedIndexedObjects.Keys[sensorManagedIndexedObjects.IndexOfValue(detected.Value.GetInstanceID())])].Distance = detected.Key;
                        //packed object distance updated. //this is ugly as hell but should work.
                        indexesByDistance.RemoveAt(indexesByDistance.IndexOfValue(sensorManagedIndexedObjects.Keys[sensorManagedIndexedObjects.IndexOfValue(detected.Value.GetInstanceID())]));
                        indexesByDistance.Add(detected.Key,sensorManagedIndexedObjects.Keys[sensorManagedIndexedObjects.IndexOfValue(detected.Value.GetInstanceID())]);
                        
                        //update distance end.
                    }
                    //copy object to cleanup list!
                    objectsCopy.Add(detected.Key,detected.Value);
                } // end of object sorting
                //start of object cleanup
                //Start by loading up managedObjectsList.
                foreach (KeyValuePair<int, int> managedObjectToBeValidated in sensorManagedIndexedObjects)
                {
                    //check if the object its in this round's object list.
                    bool found = false;
                    float keyOfFound = 0;
                    foreach (KeyValuePair<float,GameObject> copiedListData in objectsCopy)
                    {
                        if (managedObjectToBeValidated.Value != copiedListData.Value.GetInstanceID()) continue;
                        found = true;
                        keyOfFound = copiedListData.Key;
                        break;
                    }
                    if (found)
                    {
                        //object is validated and present.
                        objectsCopy.Remove(keyOfFound);
                    }
                    else
                    {
                      //object failed to validated.
                      //check if there are any other sensors validating this object
                      if (amountOfSensorsPickingUpEachObject.Values[amountOfSensorsPickingUpEachObject.IndexOfKey(managedObjectToBeValidated.Key)] == 1)
                      {
                          //this object is only kept by this sensor, complete delete it.
                          //delete from index - distance list
                          indexesByDistance.RemoveAt(indexesByDistance.IndexOfValue(managedObjectToBeValidated.Key));
                          //delete from packed object list
                          controlListOfIndexesAndPackedObjects.Remove(managedObjectToBeValidated.Key);
                          //delete from amount of sensors picking it up
                          amountOfSensorsPickingUpEachObject.Remove(managedObjectToBeValidated.Key);
                          //add to missing index values
                          missingIndexesControlList.Add(managedObjectToBeValidated.Key);
                          //mark key for removal from sensor managed index, key are being marked only cos this is inside a loop of the same list!
                          sensorManagedIndexedObjectsMarkedForRemoval.Add(managedObjectToBeValidated.Key);
                      }
                      else
                      {
                          //this object is also being kept by another sensor, delete this sensor imprint.
                          amountOfSensorsPickingUpEachObject.Values[managedObjectToBeValidated.Key]--;
                          //mark key for removal from sensor managed index, key are being marked only cos this is inside a loop of the same list!
                          sensorManagedIndexedObjectsMarkedForRemoval.Add(managedObjectToBeValidated.Key);
                      }
                    }
                }
                objectsCopy.Clear();
                foreach (int deleteMe in sensorManagedIndexedObjectsMarkedForRemoval)
                {
                    sensorManagedIndexedObjects.Remove(deleteMe);
                }
                sensorManagedIndexedObjectsMarkedForRemoval.Clear();
                //end of object cleanup
            }
        }
```