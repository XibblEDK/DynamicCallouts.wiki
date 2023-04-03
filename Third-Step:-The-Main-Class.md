# Under construction

# Main Class (EntryPoint)
## What is a Main Class?
* The Main Class is used as the Callout Package's heart. Where all the other things is put to work.

## Rename Class1.cs to Main.cs
> To do that Right Click on "Class1.cs" (Found on the right side in the Solution Explorer), then click on "Rename".

## Coding the Main Class
Our Main.cs is how we'll tell LSPDFR to load our callouts and load the player's settings etc.
```csharp
using System;
using LSPD_First_Response.Mod.API; // Here we are referencing LSPDFR, which allows us to use their functions.
using Rage; // Reference to RAGEPluginHook so we can use their functions also.

namespace ExampleCallouts 
{
    public class Main : Plugin
    {
        public override void Initialize()
        {
            Functions.OnOnDutyStateChanged += Functions_OnOnDutyStateChanged;
        }

        private void Functions_OnOnDutyStateChanged(bool onDuty)
        {
            if (onDuty)
            {
                GameFiber.StartNew(delegate
                {
                    RegisterCallouts();
                    Game.Console.Print("ExampleCallouts has successfully loaded");
                    Game.DisplayNotification("3dtextures", "mpgroundlogo_cops" "ExampleCallouts", "By ME!", "~g~successfully loaded!~s~ Have a great shift!");
                });
            }
        }

        private static void RegisterCallouts()
        {
            // Here we're going to register our callouts to lspdfr so we can respond to them inside GTA V.
        }
    }
}
```