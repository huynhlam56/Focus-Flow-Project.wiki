## Users
* C: As a new user, I'd like to be able to sign up for an account so that I can start organizing myself.
* R: As a current user, I want to be able to see all my tasks and events, as well as friends' tasks if they choose to share it on the /all-tasks page
* U: As a current user, I want to be able to update my account information should anything change on the /user/userId/edit
* D: As a current user, I want to be able to delete my account if I no longer want it. 

## Tasks
As a current logged in user...
* C: I want to be able to create a task that will have to be completed the day of on the /tasks page
* R: I want to be able to see all my tasks for the day on the /tasks page
* U: I want to be able to update the details of a task on the /tasks/edit page
* D: I want to be able to delete a task once its been completed or if it's not relevant anymore 

## Notes
As a current logged in user...
* C: I want to be able to write notes for a specific task on the /task/:taskId/notes/new
* R: I want to be able to see my notes on a task on the /tasks/taskId page
* U: I want to be able to update/edit my notes if anything changes on the /task/:taskId/notes/:noteId/edit
* D: I want to be able to delete note on the tag if it is no longer relevant 

## Events 
As a current logged in user, I want to be able to...
* C: Create an event on the /events/new
* R: See all my events and friends' events if they are public /events
* U: Update my event if anything changes /events/eventId/edit
* D: Delete event if it is no longer relevant 

## Comments
As a current logged in user, I want to be able to...
* C: create comments under a friends task if they shared it with me  /friends-tasks/:id/comments/new
* R: Read all comments under a task /friends-tasks
* U: Update my own comment /friends-tasks/:id/comments/:commentId/edit
* D: Delete my comment