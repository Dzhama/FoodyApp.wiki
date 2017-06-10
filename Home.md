# High Level Game Plan

# About

User is able to flip through photos of geolocation based places. User can either LIKE or DISLIKE a place. This is stored.

Sometime in the future, if user is looking for a place to eat, user can **search** his saved LIKEs to get a suggestion based on location.

# Schema

```
{
"users": {
    "userId": {
        "name",
        "places": [ placeIds ]
    }
}
}
```

# Game Plan

1. First go through a simple step by step firebase tutorial - get the db going, etc. Fake out the schema above 
3. Hook up [place search](https://developers.google.com/maps/documentation/javascript/places#place_searches) and [place detail](https://developers.google.com/maps/documentation/javascript/places#place_details) (more info on [place photos](https://developers.google.com/places/web-service/photos))
4. hook up firebase so that when user likes a photo it gets saved
2. Go through firebase authentication tutorial (google auth)
5. build a way for user to search for **his** saved places


# Resources

1. [UI Toolkit for React-Native](http://shoutem.github.io/docs/ui-toolkit/components/dropdown-menu)
2. [UI Toolkit 2](https://nativebase.io/)