### Two timers
There are two Timers in the application, one for the player and one for refreshing controls on the UserInterface (UI)

### Timer for Player
Is located in the Mmultitool library and is responsible for the exact timing of the MIDI events to be played. Since this timer runs at a high frequency, it places a certain burden on the system resources. As a compromise, the interval is set to 3 milliseconds instead of the maximum possible interval of 1 millisecond.   
The timer tick serves two time bases, one for the TrackPlayer and the other for the SequencePlayer.

![MMT Player Timer](https://github.com/user-attachments/assets/6a844167-eb7b-44c7-b760-ccb14fac8625)  
Please note that MIDI output from the library is handled using RaiseEvent. This separates the library from the application. The application only needs to handle the library's events and isn't tied to a specific MIDI IO.

---
### Timer for Screen Refresh
Located in the application, not in the library. The interval is set to 50 milliseconds, so it is executed about 20 times per second. This timer is only needed by the user interface (UI). The player runs independently, although it provides some notifications for the UI.  
An example of a UI control is the player position display. Updating via the player would be a drain on system resources and unnecessary. A slower update via screen refresh makes sense.  
For larger controls like TrackView, querying 'IsVisible' is useful. This can save a lot of effort, since only visible controls need to be updated.


![MMT Refresh Timer](https://github.com/user-attachments/assets/386defd5-63be-4594-b984-021a08b59d66)
