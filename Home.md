# Introduction
## Readme files
There should be two readme files, one in english and one in polish language. Name for each file has to follow `readme<locale>.md` pattern in camelCase eg. `readmePl.md`. Markdown formatting syntax should be compliant with github's flavored markdown. See this [guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) 
## Logo
At this moment there are no restrictions to logo file, other than that it has to be an image file and named exactly `logo.<extension>` (extension for example jpg, png, webp etc.)
## Config
For now `config.json` structure and type for each property look like this:
```ts
{
  "name": string,
  "technologies": string[],
  "description_pl": string,
  "description_en": string,
  "contributors": [
    {
      "name": string,
      "url": string
    }
  ]
}
```
- **Name** - 
- **Technologies** -
- **description_pl/en** -
- **contributors** - 