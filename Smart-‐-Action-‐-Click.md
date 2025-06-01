The _**Click Action**_ is executing a click gesture on your device touch screen. 

> [!NOTE]
> The execution of your Scenario will wait until the click gesture is completed before resuming.

<br>

<table width="100%">
  <tr>
    <td width="20%">
      <a href="https://github.com/user-attachments/assets/3de36e63-7229-48e6-9198-03430cb98fcf" target="_blank">
        <img src="https://github.com/user-attachments/assets/3de36e63-7229-48e6-9198-03430cb98fcf" alt="Image">
      </a>
    </td>
    <td width="80%" style="padding-left: 16px;">
      The Click Action menu can be accessed from the Action list, by creating/editing one. Like any other element in your scenario, you can set a name in order to easily identify what this Click Action is doing when you come back later for edition.
    </td>
  </tr>
</table>


## Duration

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/69cb5a4e-58da-46e7-89f3-787b884db5cb" target="_blank">
          <img src="https://github.com/user-attachments/assets/69cb5a4e-58da-46e7-89f3-787b884db5cb" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Duration of the Click. This is the delay between the press and the release of the click gesture, in milliseconds.
    </td>
  </tr>
</table>


## Click On

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/a2631769-82c6-4b84-a54b-2ee1e0112e2a" target="_blank">
          <img src="https://github.com/user-attachments/assets/a2631769-82c6-4b84-a54b-2ee1e0112e2a" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Select the type of click
    </td>
  </tr>

  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/e5a0e96c-ed92-47f9-8425-be6e34b54da2" target="_blank">
          <img src="https://github.com/user-attachments/assets/e5a0e96c-ed92-47f9-8425-be6e34b54da2" alt="Image" height="50">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p><strong>Click on position</string></p>
      Default type of click, select directly the position where the click will be executed. This enables the _Position selection_ option.
    </td>
  </tr>

  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/f3387881-e62a-4024-8493-80193ace91fd" target="_blank">
          <img src="https://github.com/user-attachments/assets/f3387881-e62a-4024-8493-80193ace91fd" alt="Image" height="50">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p><strong>Click on condition</string></p>
      <p>Click on a detected position. Depending on the <em>Condition Operator</em> defined in your Screen Event, the behaviour will differ:</p>
      <ul>
        <li><strong>AND</strong> The <em>Click on a condition</em> option will enables, allowing you to select a Screen Condition that will be clicked on when detected. Useful for moving targets.</li>
        <li><strong>OR</strong> The click will be executed on the first detected Screen Condition of your event.</li>
      </ul>
      <p>In both case, selecting <em>Click on condition</em> will enables the <em>Click offset</em> option</p>
    </td>
  </tr>
</table>


## Click Position

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/dcdda5b2-742e-4a0a-8a5c-e5dcedba28fc" target="_blank">
          <img src="https://github.com/user-attachments/assets/69cb5a4e-58da-46e7-89f3-787b884db5cb" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Set/Change the position of the click. Visible only when the <em>Click On</em> option is set to <em>Click on position</em>
    </td>
  </tr>
</table>


## Click Condition

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/6ec00aea-3735-42a6-a6d2-23bb8219c122" target="_blank">
          <img src="https://github.com/user-attachments/assets/6ec00aea-3735-42a6-a6d2-23bb8219c122" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Set/Change the Screen Condition to click on. Visible only when the <em>Click On</em> option is set to <em>Click on condition</em> and when the attached <strong><em>Screen Event</em></strong> <em>Condition operator</em> option is AND.
    </td>
  </tr>
</table>


## Click Offset

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/bdac108c-2263-48e8-be60-3321fec8d3c4" target="_blank">
          <img src="https://github.com/user-attachments/assets/bdac108c-2263-48e8-be60-3321fec8d3c4" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p>Set/Change the offset of the click. Visible only when Visible only when the <em>Click On</em> option is set to <em>Click on condition</em></p>
      When clicking on a detected position, Klick'r is always clicking on the center of the detected Screen Condition. The offset options allows you 
      to control where Klick'r will click relatively to the Screen Condition center.
    </td>
  </tr>
</table>