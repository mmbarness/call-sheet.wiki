## Background
The point of this project is to render in visual form a director's tendency to work with the same cast and crew. Most people are aware that Scorsese often works with De Niro, and film nerds might know Thelma Schoonmaker's edited all of his movies, but unless one builds something like I'm proposing it's impossible to know with any kind of thoroughness exactly what percentage of the cast and crew of a given movie are people the director's already worked with. This is what I aim to visualize. 

## Functionality & MVP 
With the Call Sheet visualizer, users will be able to:
* [ ] View a primary set of visuals that include statistics on which directors have the longest running relationships with particular actors and crewmembers, which directors have the highest overall percentage of collaborations across their work, and which directors have the least
* [ ] Search for any director on imdb
* [ ] Be presented with the director's overall tendency to work with the same cast/crew- this will be assigned a name I have yet to come up with
* [ ] Be able to click on a particular movie and see what percentage of the cast/crew from that movie appear elsewhere in the director's filmography
Will also include: 
* [ ] an about modal
* [ ] a readme

## Architecture and Technologies
Will be using the following: 
* `javascript` for everything
* `d3` for visualizing data 
* `tmdb API` and `omdb API` to fetch the required movie data
* `underscore` for utility-type function assistance 
Files/scripts: 
* `index.js` will serve as the entrypoint
* `vis.js` will work with the d3 to visualize data
* `utils.js` will perform fetch requests to the movie apis

## Timeline 
**Day 1**: Get up and running, and ideally into the APIs i'll be working with.   
**Day 2**: Work through the fetches and data processing necessary to represent the data.   
**Day 3**: Visualize! Get familiar with D3 and begin implementing the DOM.   
**Day 4**: More visualization, and style the elements.   
