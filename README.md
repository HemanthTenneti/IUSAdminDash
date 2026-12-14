# IUS Administrator Dashboard 2023

Admin dashboard for Indus Universal School's 2023 website redesign project, undertaken by the STEM department of 2023. Staff sign in here to update the content that the school website shows.

## What it does

- **Sign-in:** email and password through Firebase Authentication; every page checks the session.
- **Announcements:** write and publish announcements in a block editor (EditorJS) with headings, lists, tables, images and attachments.
- **Gallery:** create, edit and delete photo albums. Images are compressed in the browser before upload to Firebase Storage, with upload progress shown.
- **Department members:** edit the list of department members shown on the site.

Content is stored in Firebase Realtime Database, with images in Firebase Storage.

## Members who have worked on this project

- Aaloke Eppalapalli
- Hemanth Tenneti
- Hussain Khorakiwala
- Sree Adithya

## Technologies used

### Frameworks and Services

| [**SvelteKit**](https://kit.svelte.dev/)     | [**NodeJS**](https://nodejs.org/en)         | [**Netlify**](https://www.netlify.com/) |
| -------------------------------------------- | ------------------------------------------- | --------------------------------------- |
| [**Firebase**](https://firebase.google.com/) | [**TailwindCSS**](https://tailwindcss.com/) |                                         |

### Libraries

| [**EditorJS**](https://editorjs.io/) | [**Notyf**](https://github.com/caroso1222/notyf) | [**Browser Image Compression**](https://github.com/Donaldcwl/browser-image-compression) |
| ------------------------------------ | ------------------------------------------------ |------------------------------------------------ |

### Misc Tools

| [**Phosphor Icons**](https://phosphoricons.com/) | [**VSCode**](https://code.visualstudio.com/) |
| ------------------------------------------------ | -------------------------------------------- |
| [**Figma**](https://figma.com/)                  |                                              |

## Setup for contributing

### Installing dependencies

```bash
git clone https://github.com/HemanthTenneti/IUSAdminDash.git
cd IUSAdminDash
```

To install the dependencies of this project, npm needs to be forced because of peer dependencies.

- If you use pnpm this is not required.

```bash
npm install --force
```

### Developing

Once dependencies are installed, start a development server:

```bash
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open

# for liveshare in vscode you can use this command
npm run host
```

### Building

```bash
npm run build     # production build
npm run preview   # preview the build locally
```

## Project structure

```
src/
  routes/
    +page.svelte              sign-in and home
    announcements/            announcement editor
    gallery/                  album and photo management
    departmentmembers/        department member list
    alumni/                   alumni page (placeholder)
    firebase.js               Firebase app, auth, database and storage
  lib/nav.svelte              navigation bar
```
