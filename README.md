# React basics

My first React projects, from June 2025. I made them while following a video course, one
small app for each idea. For what I build now, see [my profile](https://github.com/JordanGrieve).

| Folder | What it is | What it practises |
| --- | --- | --- |
| `customReact` | A tiny version of React's render function in plain JavaScript | How React turns objects into page elements |
| `01basicreact` | A starter app made with Create React App | Project setup |
| `01basicvite` | A starter app made with Vite | Project setup |
| `02counter` | A counter | `useState`, and updating state several times in a row |
| `tailwindcss4` | A background colour changer | Tailwind CSS |
| `05passwordgenerator` | A password generator with a copy button | `useCallback`, `useEffect`, `useRef` |
| `06currencyconverter` | A currency converter using live rates | Custom hooks, reusable components |
| `07reactRouter` | A site with several pages, including one that loads GitHub data | React Router, loaders |
| `08miniContext` | A login that shares the user between components | Context |
| `09themeswitcher` | A light and dark theme switch. Unfinished: it crashes when it loads | Context |

## Run one

You need Node.js 20.19 or newer in the 20 series, or 22.12 or newer. Each folder is its
own app, apart from `customReact`:

```bash
cd 06currencyconverter
npm install
npm run dev
```

For `01basicreact`, use `npm start` instead of `npm run dev`.

`customReact` is a plain web page that needs a small web server. Run this from the top folder
of the repo, then open http://localhost:8000/customReact/:

```bash
python -m http.server
```
