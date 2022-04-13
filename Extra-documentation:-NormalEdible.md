# What is it?

Before antyhing:  
**NOT TO BE CONFUSED WITH NormalHunger!!!.**  
this is NormalEdible.

NormalEdible is an example property you can give to other objects in unity (to be considered food in it's case).  
Warning: By default the AI process of eating food will cause the food destruction.

# How does it work?

When the object is detected by the sensor it will be filtered by the implemented interfaces INeedsConsumable, IEntityInteractable.  
the specifications of the "food" will be stored inside the object for this process removes the need to edit the AI itself in order to make custom INeedsConsumable objects.

The minimal use distance is checked by the NormalHunger Script. But the consumeItem It made inside the object NormalEdible itself to avoid custom object destruction checks (Destroy(gameObject)). 

```
        public void ConsumeItem(INeeds need)
        {
            if ((kcal - need.GetNeedExtended()) > 0)
            {
                bool tooFewLeft = ((kcal / 100) * 10) < (kcal - need.GetNeedExtended());
                kcal = kcal - need.GetNeedExtended();
                need.Intake(need.GetNeedExtended());
                if (tooFewLeft)
                {
                    Destroy(gameObject);
                }
                return;
            }
            need.Intake(kcal);
            Destroy(gameObject);
        }
```
The code above is where the magic happens.
