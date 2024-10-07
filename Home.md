# jellyfin-plugin-calibre
This [Jellyfin](https://jellyfin.org/) plugin adds metadata from user's [Calibre](https://calibre-ebook.com/) library by reading the `metadata.opf` Calibre uses as backup.
<br>Based on the [Bookshelf plugin](https://github.com/jellyfin/jellyfin-plugin-bookshelf)
## How to download
### From Repository
1. Add [link](https://raw.githubusercontent.com/AshleyDeo/jellyfin-plugin-calibre/main/manifest.json) to Plugin Repository
```
https://raw.githubusercontent.com/AshleyDeo/jellyfin-plugin-calibre/main/manifest.json
```
2. Install the "Calibre" plugin from the catalog

### From .zip file
1. Download the .zip file from the [release page](https://github.com/AshleyDeo/jellyfin-plugin-calibre/releases)
2. Extract it and place the .dll file in a folder called ```plugins/Calibre``` under the [program data directory or inside the portable install directory](https://jellyfin.org/docs/general/server/plugins).
3. Restart Jellyfin.

## Setup
1. Add the folder where your Calibre library is located to Jellyfin
2. On **Admin Dashboard**, go to **My Plugins** (you can configure the settings for all your plugins here)
3. Click **Calibre Plugin**
4. The Configuration page will show all folders added to Book Libraries. Underneath are dropdowns for each folder and its sections.
5. Add your columns to the sections.
6. Press Save at the bottom and refresh/replace the metadata for that library in Jellyfin.

### Adding columns
`default` means that section parses Calibre's predefined columns. You can remove default if it adds info you don't want or you can keep it and add other columns to add additional metadata.
<br>Custom Data: Place the **Lookup name** of any custom columns created in Calibre into the section as long as it has **NO CODE**. Multiple columns can be added except for ratings.
<div style="margin:0;">

**Example:**
<div style="margin-left:1.5rem;">

In Calibre, the custom column Content Rating has a lookup name `content_rating`
<div><img src="https://github.com/AshleyDeo/jellyfin-plugin-calibre/blob/main/docs/CalibreParentalRating.png?raw=true" width="50%" height="auto"></div>

In Jellyfin, add `content_rating` to Parental Rating
<div><img src="https://github.com/AshleyDeo/jellyfin-plugin-calibre/blob/main/docs/JellyfinParentalRating.png?raw=true" width="50%" height="auto"></div>

After refreshing the metadata, the Book page has a Parental Rating
<div><img src="https://github.com/AshleyDeo/jellyfin-plugin-calibre/blob/main/docs/JellyfinComic.png?raw=true" style="max-width:75%"></div>
</div>

#### Jellyfin Metadata
- `Genres` : Genre list (`default` takes `<dc:subject>` from opf or lookup name: `tags`)
- `Tags` : Tag list (`default` takes `<dc:subject>` from opf or lookup name: `tags`)
- `Artists` : Person [Music/Audio/Sometimes art] (`default` takes `opf:role="art"` role from opf)
- `Authors` : Person (`default` takes `opf:role="aut"` role from opf)
- `Colorists` : Person
- `CoverArtists` : Person
- `Editors` : Person (`default` takes `opf:role="edt"` role from opf)
- `Illustrators` : Person (`default` takes `opf:role="ill"` role from opf)
- `Inkers` : Person
- `Letterers` : Person
- `Pencillers` : Person
- `Other People` : Person (`default` takes `opf:role="oth"` role from opf)
- `Translators` : Person (`default` takes `opf:role="trl"` role from opf)
- `Writers` : Person
- `Community Rating` : Rating[Number: 0-10] (Can take only one column. `default` takes `"calibre:rating"` from opf or lookup name:`rating`)
- `Parental Rating` : 
- `Community Rating` : Rating[Number/String] (Can take only one column)
- `Custom Rating` : Rating[Number/String] (Can take only one column)

#### Limitations
* Parses only user created columns
* Can **NOT** parse columns with code

#### Optimal Setup:
* Genres: Make a custom column for genres
* Tags: Make a custom column for tags
* Person: Calibre column type is "Comma-separated text, like tags, shown in the Tag browser" and Names checked
* Rating: Calibre column type is "Text, but with a fixed set of permitted values"

### Known Bugs
- Folders have duplicates on the Configuration Page <br> **Cause**: Pressing back the returning to the configuration page <br> >> **Solution: Refresh the page**
- When on Genre/Tags are on `default`, it randomly chooses which is a Genre and the rest are Tags
- Genres don't display in Jellyfin for some books
- Parental Rating doesn't show up in Jellyfin for some books