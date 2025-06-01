The _**Notification Action**_ is sending an Android Notification of your choice to your device. 

> [!NOTE]
> * Notification are batched to be sent every seconds instead of the regular Scenario execution speed (120 times per seconds maximum). This is required in order to avoid for Klick'r to be flagged as spamming applicationby Android.
> * Unlike most other _**Actions**_, the Scenario execution will not wait for the notification to be sent before resuming.

<br>

<table width="100%">
  <tr>
    <td width="20%">
      <a href="https://github.com/user-attachments/assets/1f27715e-5cb8-410b-9b0e-d2134e662a99" target="_blank">
        <img src="https://github.com/user-attachments/assets/1f27715e-5cb8-410b-9b0e-d2134e662a99" alt="Image">
      </a>
    </td>
    <td width="80%" style="padding-left: 16px;">
      The Notification Action menu can be accessed from the Action list, by creating/editing one. Like any other element in your scenario, you can set a name in order to easily identify what this Notification Action is doing when you come back later for edition.
    </td>
  </tr>
</table>


<br>

## Content

The text that will be displayed in your notification. It can be a text, or the value of a _**Counter**_.

### Text

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/49531b9c-06eb-411b-beba-c080c9c6a368" target="_blank">
          <img src="https://github.com/user-attachments/assets/49531b9c-06eb-411b-beba-c080c9c6a368" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Display a static text in the notification.
    </td>
  </tr>
</table>


### Counter

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/156066fd-3a9d-4872-bc4d-af2ad6f55716" target="_blank">
          <img src="https://github.com/user-attachments/assets/156066fd-3a9d-4872-bc4d-af2ad6f55716" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Display the value of a Counter in the notification. A Counter can be defined using the <strong><em>Counter Action</strong></em>
    </td>
  </tr>
</table>


<br>

## Importance

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/9c8b069d-e531-4f56-9ac9-4bc4c530562a" target="_blank">
          <img src="https://github.com/user-attachments/assets/9c8b069d-e531-4f56-9ac9-4bc4c530562a" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      How the notification will be notified on your phone. It can be silent, with a sound or with a sound and visible on screen. This behaviour will be impacted depending you on Android OS and your notification permissions.
    </td>
  </tr>
</table>