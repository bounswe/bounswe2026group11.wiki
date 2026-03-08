## Sequence Diagram

1)Host user logged in.

2)Opened 'Organized Events' page and chose the appropriate event.

3)Updated event details (Time/Location), triggering createNewVersion() and updateChangelog().

4)System looped through participants and called updateParticipation() to set status to 'WaitingConfirmation'.

5)Participant received a critical change notification.

6)Participant chose 'Reconfirm Attendance', calling updateParticipation() to set status back to 'Approved'.

<p align="center">
  <img src="https://github.com/user-attachments/assets/73a026b3-ee91-4137-9d4a-04b176390b5b"
       alt="Sequence Diagram"
       width="800">

</p>
