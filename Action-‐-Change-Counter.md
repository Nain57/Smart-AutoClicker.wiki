The _**Change Counter Action**_ is changing the value of a _**Counter**_ in order to use its value later in a _**Notification Action**_, a _**Counter Reached Condition**_ or another _**Change Counter Action**_. 

> [!NOTE]
> * Unlike other Scenario items, _**Counters**_ are not directly created. Instead, they are automatically created for you when you create an _**Action**_ or a _**Condition**_ that references them.
> * By default, all _**Counters**_ are equals to 0
> * To verify the value of a _**Counter**_, use a <a href="https://github.com/Nain57/Smart-AutoClicker/wiki/Condition-‐-Trigger-‐-Counter-Reached" target="_blank">Counter Reached Trigger Condition</a>
> * To display the value of a _**Counter**_, use a <a href="https://github.com/Nain57/Smart-AutoClicker/wiki/Action-‐-Notification" target="_blank">Notification Action</a>

<br>

<table width="100%">
  <tr>
    <td width="20%">
      <a href="https://github.com/user-attachments/assets/56d163dd-f71e-4cec-8de4-ca72ddcc551d" target="_blank">
        <img src="https://github.com/user-attachments/assets/56d163dd-f71e-4cec-8de4-ca72ddcc551d" alt="Image">
      </a>
    </td>
    <td width="80%" style="padding-left: 16px;">
      The Change Counter Action menu can be accessed from the Action list, by creating/editing one. Like any other element in your scenario, you can set a name in order to easily identify what this Change Counter Action is doing when you come back later for edition.
    </td>
  </tr>
</table>


<br>

## Name

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/cfbb5687-b4bf-4766-9ddb-9fd036212f13" target="_blank">
          <img src="https://github.com/user-attachments/assets/cfbb5687-b4bf-4766-9ddb-9fd036212f13" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      Unique identifier of the Counter. That this name that will be used when referencing it in other Actions/Conditions.
    </td>
  </tr>
</table>


## Operation

### Static Value

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/2d74bb74-1945-4dc4-b327-bf8ce9d87302" target="_blank">
          <img src="https://github.com/user-attachments/assets/2d74bb74-1945-4dc4-b327-bf8ce9d87302" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p>Apply the defined operation with the provided value as operand.</p>
      <p>Example: If the current counter value is 10, and you have defined + and 5, when exeucted, this action will do 10 + 5 = 15. Then, the next time the same action will be executed, it will be 15 + 5 = 20 (unless another Action have changed its value in between)</p>
    </td>
  </tr>
</table>


### Counter Value

<table width="100%">
  <tr>
    <td width="20%">
      <div align="center">
        <a href="https://github.com/user-attachments/assets/050164bb-24f7-48c0-a7bc-c8bf84f92754" target="_blank">
          <img src="https://github.com/user-attachments/assets/050164bb-24f7-48c0-a7bc-c8bf84f92754" alt="Image">
        </a>
      </div>
    </td>
    <td width="80%" style="padding-left: 16px;">
      <p>Apply the defined operation with the value of another Counter as operand.</p>
      <p>Example: If the current counter value is 10, and you have another counter with the value set to 8, when exeucted, this action will do 10 + 8 = 18. Then, the next time the same action will be executed, it will be 18 + 8 = 26 (unless another Action have changed its value in between)</p>
    </td>
  </tr>
</table>