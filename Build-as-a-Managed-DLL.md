To build UniRX into a dll.
I used Windows with Rider and Unity 2020.2.0a10 (installed via Unity Hub)

1. Clone UniRx from Github

2. Open the UniRx in Unity version.

![image](https://user-images.githubusercontent.com/1968109/82095255-d1ba9580-9752-11ea-90a2-416a6b624af7.png)

Select your version of unity.

![image](https://user-images.githubusercontent.com/1968109/82095556-5efdea00-9753-11ea-8875-cd8c16c918f2.png)

Double click it, click Confirm to upgrade the Project to a newer version of Unity.
Note: This will take some time as the Package Manager fixes references/imports.

There may be some info/warnings that can be ignored.
![image](https://user-images.githubusercontent.com/1968109/82095652-979dc380-9753-11ea-93ea-915a60022bf7.png)

If you open the scene in Assets\Plugins\UniRx\Examples Sample12Scene and run it, it should work.
Typing in the text box will have a delayed output on a text label below it.

3. Double click one of the Example .cs files to open your IDE e.g. Rider or Visual Studio.

Note: For Rider this is necessary as it installs to the current Unity Project based on the Editor it was opened from. If you simply open the solution in Rider it might load up with a previous version of Unity which is no good.

4. Switch to Solution View

![image](https://user-images.githubusercontent.com/1968109/82096983-172c9200-9756-11ea-9310-7b1eba6ca681.png)

5. Right Click Build Solution on the UniRx.

![image](https://user-images.githubusercontent.com/1968109/82097002-23b0ea80-9756-11ea-8044-d2adb9120f0d.png)


6. If build is successful Dll's can now be found in UniRx\obj\Debug

![image](https://user-images.githubusercontent.com/1968109/82096512-40005780-9755-11ea-8afd-a588f0ed57ba.png)

7. Now the UniRx.dll can be dragged into another Unity Project like you would with any asset, so long as it is the same version of Unity and same .Net version.

To test this I dragged the UniRx.dll into my assets pane in Unity.
Then I added a script to a game object and put this into the start method.
And added the ```csharp
using UniRx;```
 namespace.

```csharp
ObservableWWW.Get("https://google.com/")
.Subscribe(
           x => Debug.Log(x.Substring(0, 100)), // onSuccess
           ex => Debug.LogException(ex)); // onError
```

When I ran the game I saw HTML in the Console.

![image](https://user-images.githubusercontent.com/1968109/82097622-5b6c6200-9757-11ea-936e-5d14702c812a.png)


Note: I first tried opening the solution after cloning without opening in Unity first.
This had thousands of errors as references/paths were all kinds of wrong.
Open it in unity first and let the package manager work its magic...

This is probably a beginner mistake but worth noting as others who have not built a DLL for Unity for this project would probably run into it like I did...