The _**Timer Reached Trigger Condition**_ is verifying if the delay since the parent _**Trigger Event**_ has been enabled has reached a certain value.
Useful to execute something after a certain set of time while still detecting.

> [!NOTE]
> * If the parent _**Trigger Event**_ is enabled on start, the timer will start with the _**Scenario**_ start.
> * Disabling/Enabling the parent _**Trigger Event**_ will restart the timer.
> * If the parent _**Trigger Event**_ is activated again while already activated, nothing will happen (even if the timer have been reached)

<br>

<table width="100%">
  <tr>
    <td width="20%">
      <a href="https://github.com/user-attachments/assets/559b71a7-928c-4fd8-96c3-15a9f0009bb4" target="_blank">
        <img src="https://github.com/user-attachments/assets/559b71a7-928c-4fd8-96c3-15a9f0009bb4" alt="Image">
      </a>
    </td>
    <td width="80%" style="padding-left: 16px;">
      The Timer Reached Condition menu can be accessed from the Trigger Condition list, by creating/editing one. Like any other element in your scenario, you can set a name in order to easily identify what this Timer Reached Condition is doing when you come back later for edition.
    </td>
  </tr>
</table>


## Duration

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/4a5eb0b2-3df7-48cd-8e50-e8f5e648f128" target="_blank">
          <img src="https://github.com/user-attachments/assets/4a5eb0b2-3df7-48cd-8e50-e8f5e648f128" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Duration and unit of the Timer. Once reached, this Trigger Condition will be fulfilled.
    </td>
  </tr>
</table>


## Restart when reached

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/69481020-3a83-40cd-a720-a1ac40d066e2" target="_blank">
          <img src="https://github.com/user-attachments/assets/69481020-3a83-40cd-a720-a1ac40d066e2" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Restart the timer once the Trigger Condition has been fulfilled. Useful to create periodic Events.
    </td>
  </tr>
</table>


