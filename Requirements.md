## User Requirements
### General Requirements
1. Be able to access the system through a web browser, a usable mobile site would be nice although not required

2. Server can run on an ARM system, preferably in something easy to spin up, like a docker container, since my current home server is a RockPro64 with docker

3. Web UI does not look straight out of the 90s

4. Has fully functionality without an internet connection

### Feature Requirements
1. Easily add new and checkout items

2. Each item should belong to a category for sorting - each category should be able to have its own attribute (ex:  cables would have attributes for length and connectors), and attributes should be able to be things other than strings (like enums and numbers)

3. Creating categories should be able to be done through the web UI, preferably editing categories as well - some kind of reasonable defaults for creating a new category, like everything needs a name

4. Be able to group categories would be nice

5. Basic Searching - be able to type something in and have it search all attributes of all items

6. Advanced searching - filter by category and attributes, be able to AND and OR search conditions together

7. Some kind of browsing that can be filtered by category

8. Any list of items shown should be able to be sorted by any of the attributes (not sure how this is going to work with categories having different attributes)