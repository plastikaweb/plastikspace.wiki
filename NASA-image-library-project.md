# NASA Image Library Analysis

- [NASA Image Library Analysis](#nasa-image-library-analysis)
  - [User cases](#user-cases)
  - [Site map](#site-map)
  - [Pages](#pages)
    - [Search](#search)
      - [Elements](#elements)
    - [FAQ](#faq)
      - [Elements](#elements-1)
    - [About me](#about-me)
      - [Elements](#elements-2)
  - [Libraries & technologies](#libraries--technologies)
  - [Content sources](#content-sources)

## User cases

- As a user, I should be able to see a list of images.
- As a user, I should be able to filter the list of images by a search key.
- As a user, I should be able to filter the list by init and end dates.
- As a user, I should be able to see pagination buttons with prev & next buttons and from & to record numbers.
- As a user, I should be able to see total pagination records.

***

- As a user, I should be able to see the details of a picture (a unique URL or a dialog, or a panel on the same table).

***

- As a user, I should be able to see the reason why this app as a F.A.Q.
- As a user, I should be able to see the personal info about me page.

## Site map

<https://www.gloomaps.com/9isVRss2mp>

![sitemap](images/sitemap.png)

## Pages

### Search

![search page](images/search.png)
![search no results page](images/search-no-results.png)

#### Elements

- title: Search Pictures
- filtering
  - text
  - from to dates
  - reset button
- if no filters are applied:
  - message "Please use the filters to find something"
- if filters are applied:
  - with results:
    - table
      - fields
        - image (preview of image): html img tag
        - title: text
        - date: Date
        - location: text
      - pagination:
        - previous button
        - next button
        - 1 to 100 of total records count label
    - with no results:
      - message "Please use the filters to find something"
      - some icon to represent no results

### FAQ

![faq page](images/FAQ.png)

#### Elements

- title: F.A.Q.
- list of faqs and answers (use an expansion panel)

### About me

![about page](images/about.png)

#### Elements

- title: About me
- picture of me
- name: Carlos Matheu Armengol
- short description: a short description, 3 lines.
- links:
  - plastikaweb
  - cv
  - email

## Libraries & technologies

- Angular 14 / 15
- Nx 14
- @ngrx 14
- angular material 14 / 15
- tailwind 3
- ngx-formly

## Content sources

- <https://api.nasa.gov/>
- <https://images.nasa.gov/docs/images.nasa.gov_api_docs.pdf>
- <https://wilsjame.github.io/how-to-nasa/>
