# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Project Configuration & Environment Setup**
  Initialize the project structure. Create an `env.ts` file to validate and export environment variables (specifically `DATABASE_URL`). Configure Drizzle ORM with a basic connection setup (SQLite or Postgres). Ensure the app runs with the baseline TanStack Start configuration.

- [ ] ⏳ **Database Schema Definition**
  Define the Drizzle schema. Create tables for `bookmarks` (id, url, title, description, image_url, is_watched, created_at), `tags` (id, name, color), `bookmark_tags` (junction table), and `comments` (id, bookmark_id, content, created_at). Run the initial migration.

## Phase 2

- [ ] ⏳ **Metadata Extraction Server Function**
  Create a server-side utility/function using `cheerio` or `fetch` to scrape a given URL. It should return the OpenGraph title, description, and image. Handle errors gracefully (e.g., if the site doesn't allow scraping, return default values).

- [ ] ⏳ **Add Bookmark Feature**
  Implement the 'Add Video' UI. Create a form that accepts a URL. On submission, call the metadata server function (Task 3), then save the new bookmark to the database using Drizzle. Display a success toast on completion.

- [ ] ⏳ **Dashboard Grid View**
  Create the main dashboard page. Fetch all bookmarks from the DB using a loader. Render them in a responsive grid using a Card component displaying the thumbnail, title, and a 'Watched' badge. Handle the empty state.

- [ ] ⏳ **Bookmark Detail View**
  Create a dynamic route `/bookmark/$id`. Fetch the specific bookmark details. Display the full metadata and provide a button/link to open the original URL. If the URL is a YouTube link, attempt to render an iframe embed.

## Phase 3

- [ ] ⏳ **Tag Management System**
  Implement logic to create and assign tags. Update the 'Add/Edit Bookmark' form to include a tag selector (combobox). Allow creating new tags on the fly. Update the database queries to handle the many-to-many relationship insertion.

- [ ] ⏳ **Comments Implementation**
  Add a comment section to the Bookmark Detail View. Create a form to add a text comment. Display a list of existing comments below the video details. Use Drizzle to insert and fetch comments associated with the bookmark ID.

- [ ] ⏳ **Watched Status Toggle**
  Add a mechanism to toggle the `is_watched` status from both the Dashboard card and the Detail view. This should trigger a server action to update the DB and revalidate the UI data.

## Phase 4

- [ ] ⏳ **Filtering and Search**
  Implement a search bar and filter controls on the Dashboard. Allow filtering by 'Watched/Unwatched' status and by specific Tags. Update the database query to accept these filters dynamically.

- [ ] ⏳ **UI Polish and Error Handling**
  Refine the UI with loading skeletons for the grid and detail views. Add proper error boundaries for failed URL scraping or DB connection issues. Ensure responsive design works well on mobile.

---

_Last updated by dev0 automation_
