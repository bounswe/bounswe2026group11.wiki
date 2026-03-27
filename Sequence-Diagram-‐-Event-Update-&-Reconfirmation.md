## Sequence Diagram

1) Host user logged in
2) Opened 'Organized Events' page and fetched events via **getHostEvents()**
3) Updated event details via **editEvent()**, which triggers **updateEvent()**
4) System fetched participants using **getParticipations()**
5) In a loop, system updated statuses to **'WaitingConfirmation'** and sent notifications

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9a204cb-88bc-4b4a-84e7-bf90a17bd01e"
       alt="Sequence Diagram"
       width="800">

</p>
