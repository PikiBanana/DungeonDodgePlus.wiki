# Adding Custom Music to Dungeon Dodge Plus (DD+)

This guide will walk you through the steps to add custom music to Dungeon Dodge Plus (DD+). Follow the instructions carefully to ensure proper integration.

---

## Prerequisites

1. **Fork the Repository**
   - Create a fork of the DD+ repository.
   - Guide: [How to Fork a GitHub Repository](https://www.freecodecamp.org/news/how-to-fork-a-github-repository/)

2. **Prepare the Music File**
   - Ensure your music is in the `.ogg` format. You can use tools like [TubeRipper](https://tuberipper.cc/54/save/ogg) or [Convertio](https://convertio.co/audio-converter/) to convert files to this format.

---

## Step-by-Step Instructions

### 1. Add the Music File to the Project

- Place the `.ogg` file in the following directory:
  ```
  src/main/resources/assets/dungeondodgeplus/sounds/music/<genre>
  ```
  Replace `<genre>` with the appropriate genre name, or omit it if unnecessary.

- Update the `sounds.json` file located at:
  ```
  src/main/resources/assets/dungeondodgeplus/sounds.json
  ```

- Add an entry for the music track using this format:
  ```json
  "music.<genre>.<musicName>": {
      "subtitle": "dungeondodgeplus:music.<genre>.<musicName>.subtitle",
      "sounds": [
        {
          "name": "dungeondodgeplus:music/<genre>/<musicName>",
          "stream": true
        }
      ]
  }
  ```
  Replace `<genre>` with your selected genre (if applicable) and `<musicName>` with the file name (without the `.ogg` extension).

### 2. Register the Music in Code

- Open the `Genre.java` file located at:
  ```
  src/main/java/io/github/pikibanana/music/Genre.java
  ```

- Add your music using this format:
  ```java
  <GENRE>(
      Identifier.of("dungeondodgeplus", "music.<genre>.<musicName>")
  ),
  ```
  Ensure `<GENRE>` is in uppercase and corresponds to the genre name. Replace `<genre>` and `<musicName>` with the appropriate values.

#### Example
To add songs to the **Fruits** genre:

- In `Genre.java`, add:
  ```java
  FRUITS(
      Identifier.of("dungeondodgeplus", "music.fruits.apple"),
      Identifier.of("dungeondodgeplus", "music.fruits.banana"),
      Identifier.of("dungeondodgeplus", "music.fruits.cherry")
  ),
  ```

- In `sounds.json`, add:
  ```json
  "music.fruits.apple": {
      "subtitle": "dungeondodgeplus:music.fruits.apple.subtitle",
      "sounds": [
        {
          "name": "dungeondodgeplus:music/fruits/apple",
          "stream": true
        }
      ]
  },
  "music.fruits.banana": {
      "subtitle": "dungeondodgeplus:music.fruits.banana.subtitle",
      "sounds": [
        {
          "name": "dungeondodgeplus:music/fruits/banana",
          "stream": true
        }
      ]
  },
  "music.fruits.cherry": {
      "subtitle": "dungeondodgeplus:music.fruits.cherry.subtitle",
      "sounds": [
        {
          "name": "dungeondodgeplus:music/fruits/cherry",
          "stream": true
        }
      ]
  }
  ```

- In `en_us.json`, add:
  ```json
  "dungeondodgeplus:music.fruits.apple.subtitle": "Apple started playing...",
  "dungeondodgeplus:music.fruits.banana.subtitle": "Banana started playing...",
  "dungeondodgeplus:music.fruits.cherry.subtitle": "Cherry started playing..."
  ```

### 3. Activate the Music

- Open the `MusicManager.java` file located at:
  ```
  src/main/java/io/github/pikibanana/music/MusicManager.java
  ```

- Find this line:
  ```java
  private static final List<Genre> ACTIVE_GENRES = List.of(Genre.LOFI, Genre.JAZZ);
  ```

- Add your genre to the list. For example:
  ```java
  private static final List<Genre> ACTIVE_GENRES = List.of(Genre.LOFI, Genre.JAZZ, Genre.FRUITS);
  ```

### 4. Add Subtitles

- Open the `en_us.json` file located at:
  ```
  src/main/resources/assets/dungeondodgeplus/lang/en_us.json
  ```

- Add a subtitle entry for your track:
  ```json
  "dungeondodgeplus:music.<genre>.<musicName>.subtitle": "<musicName> started playing..."
  ```
  Replace `<genre>` and `<musicName>` with the appropriate values, and customize the subtitle text as desired.

---

## Example Workflow

To add songs **Apple**, **Banana**, and **Cherry** to the **Fruits** genre:

1. Add `apple.ogg`, `banana.ogg`, and `cherry.ogg` to:
   ```
   src/main/resources/assets/dungeondodgeplus/sounds/music/fruits
   ```

2. Update `sounds.json`:
   ```json
   "music.fruits.apple": {
       "subtitle": "dungeondodgeplus:music.fruits.apple.subtitle",
       "sounds": [
         {
           "name": "dungeondodgeplus:music/fruits/apple",
           "stream": true
         }
       ]
   },
   "music.fruits.banana": {
       "subtitle": "dungeondodgeplus:music.fruits.banana.subtitle",
       "sounds": [
         {
           "name": "dungeondodgeplus:music/fruits/banana",
           "stream": true
         }
       ]
   },
   "music.fruits.cherry": {
       "subtitle": "dungeondodgeplus:music.fruits.cherry.subtitle",
       "sounds": [
         {
           "name": "dungeondodgeplus:music/fruits/cherry",
           "stream": true
         }
       ]
   }
   ```

3. In `Genre.java`, add:
   ```java
   FRUITS(
       Identifier.of("dungeondodgeplus", "music.fruits.apple"),
       Identifier.of("dungeondodgeplus", "music.fruits.banana"),
       Identifier.of("dungeondodgeplus", "music.fruits.cherry")
   ),
   ```

4. In `MusicManager.java`, update:
   ```java
   private static final List<Genre> ACTIVE_GENRES = List.of(Genre.LOFI, Genre.JAZZ, Genre.FRUITS);
   ```

5. In `en_us.json`, add:
   ```json
   "dungeondodgeplus:music.fruits.apple.subtitle": "Apple started playing...",
   "dungeondodgeplus:music.fruits.banana.subtitle": "Banana started playing...",
   "dungeondodgeplus:music.fruits.cherry.subtitle": "Cherry started playing..."
   ```

---

You’re all set! Check the [Extra Information](https://github.com/PikiBanana/DungeonDodgePlus/wiki#prerequisites) on how to build the jar file!