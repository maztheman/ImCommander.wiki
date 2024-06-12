# Welcome to the ImCommander wiki!

# TODO list

## Monitor file changes

- [ ] Add atomic shared ptr to store the current directory contents.
- [ ] Add Background thread that polls the current directory for changes or just does a full refresh.
- [ ] When the user changes the directory, update thread or end thread and create a new thread.
- [ ] Make thread execute every 100ms or so. Could make it customizable.

## Add Copy Progress frame for copying multiple files

- [ ] Update the copy / move functions to create directories first
- [ ] Create copy progress fame
  - [ ] Show Directory creation progress
  - [ ] Show File copy/move progress
  - [ ] Allow cancelling
  - [ ] **BONUS** **OPTIONAL** Have a bytes / second gauge (human readable).
- [ ] While copy/move/create dir have a callback that will update the copy progress frame.
- [ ] **BONUS** Make the copy/move/create dir multi-threaded.

## Settings screen

- [ ] define what program will open a certain mimetype ? default is to use "open" on macOS and "xdg-open" on linux, ShellExecute(open) on windows.
- [ ] customize viewer, internal or external
- [ ] Colors?
- [ ] Fonts ?

Will add more here.

## TC Features

So many missing TC features to list. Will attempt a full inventory at some point.