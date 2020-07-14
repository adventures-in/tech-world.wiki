# Overall App 
## Main Components 

- Auth Page 
- Navigation Rail  
- Navigation Rail Item for each section: 
  - Projects 
  - Topics
  - Profile 
- Sections 
  - see below for design notes for each section 

### Navigation Rail 

There was no way I could find to add an item at the end of the rail so I used a Column with the navigation rail and an Avatar widget. 

The problem with this method is that tapping the Avatar will not deselect the current NavigationRailItem.  The solution I think will be to navigate to a new route when the avatar is tapped.  

Animations
- [Flutter Hero Animations and PageRouteBuilder - YouTube](https://www.youtube.com/watch?v=EtImGX-5xvI&feature=youtu.be) 

Relevant Issues:
- [Implement Design for Navigation Rail · Issue #17](https://github.com/Adventures-In/Tech-World/issues/17)

## Relevant Designs 

[Ico - Social Profiles by Filip Justić for Balkan Brothers on Dribbble](https://dribbble.com/shots/6491569-Ico-Social-Profiles)

## References 

#### Navigation rail was announced in 1.17 
- [Announcing Flutter 1.17 - Flutter - Medium](https://medium.com/flutter/announcing-flutter-1-17-4182d8af7f8e)

#### Docs
- [Navigation rail - Material Design](https://material.io/components/navigation-rail)
- [NavigationRail class - material library - Dart API](https://master-api.flutter.dev/flutter/material/NavigationRail-class.html)

## XD Screenshots 

<img width="973" alt="Screen Shot 2020-06-30 at 1 37 38 am" src="https://user-images.githubusercontent.com/1059276/86026178-72021a80-ba72-11ea-9dc6-9fd8df0f6a1e.png">

# Icons 

https://material.io/resources/icons/

