This project shows the Adapter design pattern with a media player example.
AudioPlayer can play mp3 files directly, but for mp4 and vlc it uses MediaAdapter.
The adapter converts the play request into calls to Mp4Player or VlcPlayer, making them work through a single interface.
Running the program plays mp3, mp4, and vlc files and shows an error for unsupported formats like avi.
