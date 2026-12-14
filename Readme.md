# PlexiTrack

![PlexiTrack Logo](https://via.placeholder.com/300x150.png?text=PlexiTrack)

PlexiTrack is a web-based tool to scan your Plex TV show library and track missing episodes, and to manage manually entered movies to watch. It integrates with Prowlarr and qBittorrent to help you find and download content.

## Key Features

-   **TV Show Tracking**: Scans your Plex TV show library and shows you which episodes are missing based on TMDb.
-   **Manual Movie Tracking**: Movies are not tracked from your Plex library; you enter a movie to watch for, and it becomes available once TMDb has a digital/physical/streaming release.
-   **Prowlarr Integration**: Search for missing content on your Prowlarr indexers directly from the web interface.
-   **qBittorrent Integration**: Send downloads directly to qBittorrent with the correct category.
-   **Dockerized**: Easy to set up and run with Docker Compose.
-   **Web Interface**: Modern and easy-to-use web interface to view your library status and manage downloads.

## Getting Started

### Prerequisites

-   Docker and Docker Compose installed on your system.
-   A running Plex Media Server.
-   A running Prowlarr instance.
-   A running qBittorrent instance.

### Installation

1.  **Clone the repository (or download the source code):**
    ```sh
    git clone https://github.com/your-username/plexitrack.git
    cd plexitrack
    ```

2.  **Configure the application:**
    -   Rename `config.json.example` to `config.json` (or create a new `config.json` file).
    -   Edit `config.json` with your details for Plex, TMDb, Prowlarr, and qBittorrent.

3.  **Build and run the application with Docker Compose:**
    ```sh
    docker-compose up --build -d
    ```

4.  **Access the web interface:**
    -   Open your web browser and go to `http://localhost:5555` (or the port you configured).

## Configuration

The application is configured via the `config.json` file. Here is an overview of the configuration options:

-   **`plex`**: Your Plex server URL, token, and library names.
-   **`tmdb`**: Your TMDb API key.
-   **`prowlarr`**: Your Prowlarr URL, API key, and category mappings.
-   **`qbittorrent`**: Your qBittorrent host, port, and API key (qBittorrent API key), and category mappings.
-   **`download_client`**: Settings for filtering search results (quality, codec, seeders).
-   **`app`**: Application settings (host, port, debug mode).

## Usage

-   **TV Shows Page**: Shows the status of your TV shows. Click the "Scan" button to scan your library.
-   **Movies Page**: Enter a movie to watch for. A movie is available (and can be searched for download) once TMDb reports a digital, physical or streaming release; movies that are only in theaters are not yet available.
-   **Search Page**: Search for torrents using Prowlarr.
-   **Downloads Page**: View the status of your downloads in qBittorrent.
-   **Settings Page**: Configure the application settings from the UI.

### Behaviour notes

-   **Missing episodes**: An episode is only reported as missing if TMDb has a release date for it and that date has already passed (and the episode is not in Plex). Episodes without a release date are never reported as missing.
-   **Grabbed episodes**: When a download is requested for an episode (via the Search link on a missing episode), the episode is marked as "Grabbed" until the next scan, when Plex reports the episode and it is marked as owned/complete.

## Screenshots

*(Placeholder for screenshots of the application)*

| TV Shows Page | Movie Collections Page |
| :-----------: | :--------------------: |
| ![TV Shows](https://via.placeholder.com/400x250.png?text=TV+Shows+Page) | ![Movie Collections](https://via.placeholder.com/400x250.png?text=Movie+Collections) |

## Contributing

Contributions are welcome! Please feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.