```js
const sampleState = 

{
    entities: {
        hikes: {
            1: {
                id: 1,
                name: "Mount Hoffman Trail",
                summary: "Mount Hoffman Trail is a 5.6 mile heavily trafficked out and back trail located near Yosemite Valley, California that features a lake and is rated as difficult. The trail is primarily used for hiking, nature trips, and bird watching and is best used from March until November.",
                description: "Centrally located at an elevation of 10,850' Yosemite's Mount Hoffman provides one of the best overall views of the park. The short hiking distance make this a popular hike. The trail to May Lake is a short and pleasant climb. From May Lake the official trail disappears and becomes somewhat steeper and there are several use trails to the summit. Route finding isn't difficult, but there is a section of loose rock to deal with.",
                contact: "Yosemite Wilderness Center (209) 372-0740",
                distance: 5.6,
                elevation_gain: 1912,
                route_type: "Out & Back",
                longitude: 37.83276,
                latitude: -119.49091,
                difficulty: "hard",
                park_id: 3
            },
            4: {
                id: 4,
                name: "Seaview and Big Springs Trails Loop",
                summary: "Seaview and Big Springs Trails Loop is a 4.3 mile heavily trafficked loop trail located near Berkeley, California that features beautiful wild flowers and is rated as moderate. The trail offers a number of activity options and is accessible year-round. Dogs and horses are also able to use this trail.",
                description: "",
                contact: "",
                distance: 4.3,
                elevation_gain: 984,
                route_type: "Loop",
                longitude: 37.9006,
                latitude: -122.24968,
                difficulty: "moderate",
                park_id: 7
            }
        },
        parks: {
            3: {
                id: 3,
                name: "Yosemite National Park",
                acreage: 759620,
                contact: "209-372-0200",
                description: "With over 3.5 million yearly visitors from throughout the world, the iconic Yosemite National Park is known for some of the most beautiful hikes and landscapes in the United States. There are over 800 miles of trails to explore through Yosemite Valley, Tuolumne Meadows, and Wawona. Yosemite has so much to see including the sequoias, the flower filed meadows and valleys left behind from the glaciers, the highest waterfall in the United States, and the spectacular Half Dome and El Capitan.",
                summary: "Looking for a great trail in Yosemite National Park, California? AllTrails has 249 great hiking trails, running trails, views trails and more, with hand-curated trail maps and driving directions as well as detailed reviews and photos from hikers, campers, and nature lovers like you. Start checking them out and you'll be out on the trail in no time!",
                park_type: "national",
                latitude: 37.83,
                longitude: -119.5
            },
            7: {
                id: 7,
                name: "Tilden Regional Park",
                acreage: 2079,
                contact: "",
                description: "Tilden Regional Park, also known as Tilden Park, is a 2,079-acre regional park in the East Bay, part of the San Francisco Bay Area in California. It is between the Berkeley Hills and San Pablo Ridge. In addition to major areas of wilderness, the park includes several developed features, including environmental education areas, extensive botanical garden, swimming lake, golf course, model farm, miniature train, merry-go-round, and event venue. ",
                summary: "Looking for a great trail in Tilden Regional Park, California? AllTrails has 50 great hiking trails, running trails, mountain biking trails and more, with hand-curated trail maps and driving directions as well as detailed reviews and photos from hikers, campers, and nature lovers like you. Start checking them out and you'll be out on the trail in no time!",
                park_type: "regional",
                latitude: 37.91644,
                longitude: -122.26278
            }
        },
        users: {
            18: {
                id: 18,
                firstName: "Benjamin",
                lastName: "Rose",
                email: "ben@fullstackproject.com",
                city: "Oakland",
                state: "CA",
                country: "United States",
                aboutMe: "",
                privacy: false,
            },
            32: {
                id: 32,
                firstName: "John",
                lastName: "Muir",
                email: "john@muirwoods.com",
                city: "",
                state: "CA",
                country: "United States",
                aboutMe: "Naturalist, enjoy getting outside and writing about it from time to time",
                privacy: false,
            }
        },
        reviews: {
            75: {
                id: 75,
                rating: 5,
                review: "Wonderful hike, beautiful scenary. Hard to find parking but worth it once we were on the trail.",
                activity: "hiking",
                activityDate: "2020-06-16",
                userId: 18,
                trailId: 1
            }
        },
        photos: {
            136: {
                id: 136,
                caption: "View from the top",
                userId: 18,
                trailId: 1
            }
        },
        tags: {
            2: {
                id: 2,
                name: "rocky",
                type: "obstacle"
            },
            3: {
                id: 3,
                name: "muddy",
                type: "obstacle"
            },
            4: {
                id: 4,
                name: "hiking",
                type: "activity"
            },
            5: {
                id: 5,
                name: "camping",
                type: "activity"
            }
        },
        taggable: {
            8: {
                id: 8,
                tagId: 2,
                taggableId: 75,
                taggableType: "Review"
            },
            14: {
                id: 14,
                tagId: 4,
                taggableId: 75,
                taggableType: "Review"
            },
            45: {
                id: 45,
                tagId: 4,
                taggableId: 1,
                taggableType: "Hike"
            },
        },
        features: {
            1: {
                id: 1,
                name: "lake"
            },
            2: {
                id: 2,
                name: "wildflowers"
            }
        },
        hikeFeatures: {
            4: {
                id: 4,
                hikeId: 1,
                featureId: 1
            }
        },
        helpfulLinks: {
            1: {
                id: 1,
                url: "http://www.facebook.com/YosemiteNPS",
                type: "facebook",
                parkId: 3
            },
            2: {
                id: 2,
                url: "http://www.nps.gov/yose/",
                type: "website",
                parkId: 3
            },
            3: {
                id: 3,
                url: "http://www.ebparks.org/parks/tilden.htm",
                type: "website",
                parkId: 7
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username or password"],
        signup: ["Email has already been used"],
        reviewForm: ["Review text cannot be blank"]
    },
    session: { currentUserId: 18}
}
```