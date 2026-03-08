## Sequence Diagram

1)Host user logged in.

2)Opened 'Organized Events' page and chose the appropriate event.

3)Updated event details via editEvent(), triggering createNewVersion() and updateChangelog().

4)System looped through participants and called updateParticipation() to set status to 'WaitingConfirmation'.

5)Participant received a critical change notification.

6)Participant chose 'Reconfirm Attendance', calling updateParticipation() to set status back to 'Approved'.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1b314cd1-5397-431a-a6a7-4a665995f05c"
       alt="Sequence Diagram"
       width="800">

</p>
