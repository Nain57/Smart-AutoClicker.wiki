The _**Counter Reached Trigger Condition**_ is verifying the value of a _**Counter**_ against a static value or another _**Counter**_ value. 

> [!NOTE]
> * Unlike other Scenario items, _**Counters**_ are not directly created. Instead, they are automatically created for you when you create an _**Action**_ or a _**Condition**_ that references them.
> * By default, all _**Counters**_ are equals to 0
> * To modify the value of a _**Counter**_, use a <a href="https://github.com/Nain57/Smart-AutoClicker/wiki/Action-‐-Change-Counter" target="_blank">Change Counter Action</a>

<br>

<table width="100%">
  <tr>
    <td width="20%">
      <a href="https://github.com/user-attachments/assets/571928c7-0796-4744-8978-4623838c0c8e" target="_blank">
        <img src="https://github.com/user-attachments/assets/571928c7-0796-4744-8978-4623838c0c8e" alt="Image">
      </a>
    </td>
    <td width="80%" style="padding-left: 16px;">
      The Counter Reached Condition menu can be accessed from the Trigger Condition list, by creating/editing one. Like any other element in your scenario, you can set a name in order to easily identify what this Counter Reached Condition is doing when you come back later for edition.
    </td>
  </tr>
</table>


<br>

## Name

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/d6bb0e1b-05dc-4b1a-9f8c-98cefeac0f72" target="_blank">
          <img src="https://github.com/user-attachments/assets/d6bb0e1b-05dc-4b1a-9f8c-98cefeac0f72" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Unique identifier of the Counter. That this name that will be used when referencing it in other Actions/Conditions.
    </td>
  </tr>
</table>


## Comparison

### Static Value

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/9f9d63d6-f576-4272-a066-9e75d1533631" target="_blank">
          <img src="https://github.com/user-attachments/assets/9f9d63d6-f576-4272-a066-9e75d1533631" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p>Verify the Counter referenced by the name option against a static number.</p>
      <p>The verification operator can be <, <=, =, >= or >. </p>
    </td>
  </tr>
</table>


### Counter Value

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/4de53b7e-f551-4d56-9f06-223be2a150b7" target="_blank">
          <img src="https://github.com/user-attachments/assets/4de53b7e-f551-4d56-9f06-223be2a150b7" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p>Verify the Counter referenced by the name option against another Counter value.</p>
      <p>The verification operator can be <, <=, =, >= or >.</p>
    </td>
  </tr>
</table>