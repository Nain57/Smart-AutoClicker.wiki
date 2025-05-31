# Capture

When creating a new _**Image Condition**_, you will be prompted first to take a screenshot. This screenshot must contains what you want to verify during your _**Smart Scenario**_ execution.

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/d2804442-4e87-4d8a-8ad5-63142e9f6fc1" target="_blank">
          <img src="https://github.com/user-attachments/assets/d2804442-4e87-4d8a-8ad5-63142e9f6fc1" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Once the screenshot is taken, this screen will be displayed, allowing you to crop it. You can resize the selector by dragging one of its side, move it by dragging its center, or control the zoom on the screenshot with a pinch to zoom gesture. When the selector is correctly placed, you can press validate
to move to the Screen Condition configuration dialog.
    </td>
  </tr>
</table>

This step is crucial in your _**Image Condition**_ , as you need to get the ideal picture of what you want to detect. Here are a few tips:

<table width="100%">
  <tr>
    <td width="50%">
      <div align="center">
        ❌ Don't
      </div>
    </td>
    <td width="50%">
      <div align="center">
        ✅ Do
      </div>
    </td>
  </tr>

  <tr>
    <td width="50%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/ef52a3b8-443b-4c13-a160-d179b72c5afb" target="_blank">
          <img src="https://github.com/user-attachments/assets/ef52a3b8-443b-4c13-a160-d179b72c5afbb" alt="Image" height="200">
        </a>
        <br> 
        Do not capture more than needed.
        <br> 
        Bigger capture increase the size of your scenario on your device memory and increase the processing time during execution.
      </div>
    </td>
    <td width="50%">
      <br> 
      <div align="center">
        <a href="https://github.com/user-attachments/assets/ba498e2a-df67-4228-a1ab-766d82538661" target="_blank">
          <img src="https://github.com/user-attachments/assets/ba498e2a-df67-4228-a1ab-766d82538661" alt="Image" height="200">
        </a>
        <br> 
        Capture only what you want to detect.
        <br> 
        Here, the white area wasn't providing any detection information and can be removed.
      </div>
      <br> 
    </td>
  </tr>

  <tr>
    <td width="50%">
      <br> 
      <div align="center">
        <a href="https://github.com/user-attachments/assets/0498fe07-dac2-4d27-9942-213025840a6b" target="_blank">
          <img src="https://github.com/user-attachments/assets/0498fe07-dac2-4d27-9942-213025840a6b" alt="Image" height="200">
        </a>
        <br> 
        Do not capture changing background.
        <br> 
        Klick'r won't be able to detect the Gmail icon if it moves elsewhere on the screen or if the wallpaper changes.
        <br> 
      </div>
    </td>
    <td width="50%">
      <br> 
      <div align="center">
        <a href="https://github.com/user-attachments/assets/bd19de1e-b2c1-4754-88f4-cd63fce00855" target="_blank">
          <img src="https://github.com/user-attachments/assets/bd19de1e-b2c1-4754-88f4-cd63fce00855" alt="Image" height="200">
        </a>
        <br> 
        Capture only the static part that will be displayed the same in any condition.
        <br> 
        Here, we ensure that the wallpaper is not visible in the capture, only the icon.
        <br> 
      </div>
    </td>
  </tr>

  <tr>
    <td width="50%">
      <br> 
      <div align="center">
        <a href="https://github.com/user-attachments/assets/28a2abd8-7464-496d-93cb-131277a2c3f9" target="_blank">
          <img src="https://github.com/user-attachments/assets/28a2abd8-7464-496d-93cb-131277a2c3f9" alt="Image" height="200">
        </a>
        <br> 
        Avoid very small capture with little shape information.
        <br> 
        Klick'r is scalling down the images in order to process more quickly. If you provide really small conditions with few details, it will be a pixel mush once scalled down during processing and Klick'r won't be able to detect it.
        <br> 
      </div>
    </td>
    <td width="50%">
      <br> 
      <div align="center">
        <a href="https://github.com/user-attachments/assets/198c94e7-8814-47db-a4bc-4af31ab5672c" target="_blank">
          <img src="https://github.com/user-attachments/assets/198c94e7-8814-47db-a4bc-4af31ab5672c" alt="Image" height="200">
        </a>
        <br> 
        Try to always provide as much detection information as you can
        <br> 
      </div>
    </td>
  </tr>
</table>


<br>

# Configuration

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/63b451ae-713a-4b9a-b5aa-a480414cd7dc" target="_blank">
          <img src="https://github.com/user-attachments/assets/63b451ae-713a-4b9a-b5aa-a480414cd7dc" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Once the capture is correctly defined, you can configure how Klick'r will detect and interpret your capture. 
      Like any other element in your scenario, you can set a name in order to easily identify what this Image Condition is doing when you come back later 
      for edition.
    </td>
  </tr>
</table>


## Visibility

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/65c50510-8178-4018-968a-06e89971e14c" target="_blank">
          <img src="https://github.com/user-attachments/assets/65c50510-8178-4018-968a-06e89971e14c" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Controls whether the capture must be visible on screen to fulfill the image condition.
      <ul>
        <li><strong>Visible:</strong> The capture must appear on screen.</li>
        <li><strong>Hidden:</strong> The capture must not be visible on screen.</li>
      </ul>
    </td>
  </tr>
</table>


## Detection Area

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/603958f4-69c7-455f-a995-77f0f1a071c8" target="_blank">
          <img src="https://github.com/user-attachments/assets/603958f4-69c7-455f-a995-77f0f1a071c8" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Controls on what part of the screen the capture should be detected. The detection area of an Image condition have an impact on the performance of your Smart Scenario, the bigger the area is, the slower the detection will be.
    </td>
  </tr>

  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/78a19c8b-598f-4be5-8c0a-f1a602c0b682" target="_blank">
          <img src="https://github.com/user-attachments/assets/78a19c8b-598f-4be5-8c0a-f1a602c0b682" alt="Image" height="50">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p><strong>Exact:</strong></p> 
      Verify if the capture is visible or not at the position it was made.
      Basic usecase for item that stays at the same position, selected by default.
    </td>
  </tr>

  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/c9a6a22b-e1f4-4f34-84d9-89c53969db1f" target="_blank">
          <img src="https://github.com/user-attachments/assets/c9a6a22b-e1f4-4f34-84d9-89c53969db1f" alt="Image" height="50">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p><strong>Whole Screen:</strong></p> 
      Verify if the capture is visible or not anywhere on the screen.
      Useful when tracking something that moves randomly. This is the slowest option, as this is the biggest research area possible.
    </td>
  </tr>

  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/e7fa950f-6d52-4411-823a-c9473076b63d" target="_blank">
          <img src="https://github.com/user-attachments/assets/e7fa950f-6d52-4411-823a-c9473076b63d" alt="Image" height="50">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p><strong>In Area:</strong></p>
      Verify if the capture is visible or not in a custom area.
      When selected, the <em>Detection Area</em> option become available, allowing you to select where the capture should be verified during the Smart Scenario execution.
    </td>
  </tr>
</table>


## Tolerated difference

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/7dd04214-7fa9-4418-936e-faae452a6fcb" target="_blank">
          <img src="https://github.com/user-attachments/assets/7dd04214-7fa9-4418-936e-faae452a6fcb" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p>The <strong><em>Tolerated Difference</em></strong> is the error margin you allow to Klick'r for this Screen Condition.</p>
      <p>When Klick'r is detecting images on your screen, it does some pre-processing to the device screen image in order to perform the detection more 
      quickly. By doing so, it lose some information and can rarely be 100% sure about its result. When providing whether a Screen Condition is visible 
      or not, it also provide a confidence rate on its result. (This confidence rate can be seen in the Screen Condition testing menu)</p>
      <p>For example, if you set a Tolerated Difference of 4%:</p>
      <ul>
        <li>All result with a confidence rate over 96% (100 - 4) will be considered as detected.</li>
        <li>All result with a confidence rate below 96% will be considered as not detected.</li>
      </ul>
      <p>Keep in mind that your Smart Scenario <strong><em>Detection Resosution</em></strong> will impact the confidence rate of Klick'r, so if you 
      change it, you probably want to check the result of your Screen Condition.</p>
    </td>
  </tr>
</table>
