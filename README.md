# StreamShelf

> Your personal curated video library and knowledge base.

StreamShelf is a full-stack bookmarking application designed to help you organize, track, and annotate video content from around the web. Unlike standard browser bookmarks, StreamShelf actively fetches metadata, allows for rich commenting, and helps you manage your "Watch Later" backlog effectively.

## Tech Stack

*   **Framework:** TanStack Start (React SSR)
*   **Database:** Drizzle ORM (SQLite/Postgres)
*   **Styling:** Tailwind CSS & shadcn/ui
*   **Utilities:** Cheerio (Metadata scraping)

## Features

*   **Auto-Metadata:** Paste a link, and StreamShelf grabs the title, image, and description.
*   **Organization:** Tag videos with custom categories.
*   **Knowledge Management:** Add persistent notes and comments to any video.
*   **Progress Tracking:** Mark videos as watched or to-watch.
*   **Searchable:** Filter your library by tags or watch status.

## Getting Started

1.  **Clone the repository**
    ```bash
    git clone <repo-url>
    cd streamshelf
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Setup Environment**
    Copy `.env.example` to `.env` and configure your database URL.
    ```bash
    cp .env.example .env
    ```

4.  **Run Database Migrations**
    ```bash
    npm run db:push
    ```

5.  **Start Development Server**
    ```bash
    npm run dev
    ```

## Documentation

*   [Task List](./TASKLIST.md) - Track project progress
*   [Learnings](./LEARNINGS.md) - dev logs and architectural decisions
*   [Rules](./.dev0/RULES.md) - AI coding guidelines