# HexOust

A two-player board game on a grid of hexagons, written in Java with JavaFX. Red and blue take turns placing stones and try to clear the other side off the board.

Built by a team of three for UCD's second-year software engineering project, over four sprints between February and May 2025. This repo is a fork of the team's.

## The rules, briefly

- You can place a stone anywhere that doesn't touch your own colour.
- You can join your own stones only if the move captures, which means your new group is bigger than every enemy group it touches. Those groups come off the board.

## What's in it

- The board, turn handling, move checking and captures.
- A menu, a loading screen and four save slots.
- Tests for capturing, saving and loading.

`HelloController.java` holds most of the game. `SaveAndLoad.java` handles the save slots.

## Running it

You need Java 22 and Maven:

```
mvn javafx:run
```

## What's next

The coursework is finished. These would make it easier to run and to read.

- [ ] Check that it builds from a clean clone, and fix the Maven wrapper. The `mvnw` scripts are here but their settings folder isn't.
- [ ] Take the save files and the `.idea` folder out of the repo.
- [ ] Rename `HelloController` and `HelloApplication`, and move the rules out of the screen code so they can be tested without opening a window.
- [ ] Announce a winner. The game doesn't check whether one side has been cleared off the board.
- [ ] Test more of the rules. There's one capture test today.
- [ ] Add a screenshot and a download that runs without Maven.
- [ ] Add a computer opponent.
