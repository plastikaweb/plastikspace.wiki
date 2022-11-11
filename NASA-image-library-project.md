# NASA Image Library Analysis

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

## Pages

### Search

![search page](images/search.png)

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

### FAQ

### About me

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
