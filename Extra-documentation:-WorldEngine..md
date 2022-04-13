# What is it?
WorldEngine is a entity that sets global factors like "how much kcal does one lose each day" or "what is the lenght of a day".
it's implemented once into the NormalHunger Script. The real purpose of the WorldEngine is to be an example of how to make an arbiter (the one who decides stuff).   

# Where is it in use?
Here is where the worldEngine is consulted:  normalHunger.cs  line: 213.
```
{
            //Init Needs Timers:
            dayLenght = GameObject.FindGameObjectWithTag("WorldEngineObject").GetComponent<IWorldEngine>()
                .GetDayLenght();
            needsDelta = dailyIntake / (dayLenght / needsInterval);
            //done!
```
I left the needsDelta variable purposely without use.  
insted of using the needsDelta the NormalHunger Script is using another mechanic in the update function:  
```
{
 private void Update()
        {
            if (DatabaseIsOnline())
            {
                lastTimeNeedsRolled += Time.unscaledDeltaTime;
                if (lastTimeNeedsRolled >= needsInterval)
                {
                    lastTimeNeedsRolled = 0;
                    Tick();
                }
            }
        }
```
also this:
```
        public void Tick()
        {
            Intake(-KcalLostPerTick);
        }
```
the code is set to needsInterval = 1, KcalLostPerTick = 25.  
It's taking 25kcal (1% of 2500kcal) per sec away from the AI, and this way is way better to test and make new stuff. WorldEngine is using real life values so i left it disable instead of editing these values into the WorldEngine code that is actually good as it is. 