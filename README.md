# Music Library System

A Python `Song` class that stores individual songs and tracks statistics across the library.

## Features
- Each song has a name, artist and genre
- Counts the total number of songs
- Lists unique artists and genres
- Counts songs per genre and per artist

## Example
```python
from song import Song

Song("Halo", "Beyonce", "Pop")
print(Song.count)         # 1
print(Song.genre_count)   # {'Pop': 1}
print(Song.artist_count)  # {'Beyonce': 1}
```

## Running the tests
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pytest
pytest
```

## Screenshot
![All tests passing](screenshot.png)
