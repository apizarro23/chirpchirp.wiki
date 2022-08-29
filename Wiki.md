# Welcome to the chirpchirp wiki!

***

# **DATABASE SCHEMA WITH RELATIONSHIPS**


![drawSQL-export-2022-08-29_17_23](https://user-images.githubusercontent.com/61199533/187303780-92a89c88-9322-4be7-ae1c-d3c83eb52b80.png)


***

# **FEATURE LIST**
* SPOTS
* REVIEWS

## **POTENTIAL FEATURES IF TIME ALLOWS**
* IMAGES
* BOOKINGS

***

# **PSEUDOCODE OF YOUR REDUX STATE SHAPE**
``` js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    },
    reviews: {
        reviewId: {
            reviewData,
            user: {userData of user that reviewed}.
            spot: {spotData for the review}
        },
        optionalOrderedList: []
    }
}
```



