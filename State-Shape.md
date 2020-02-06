```javascript
{
    users : {
        byId : {
            "1" : {
                id : "1",
                first_name : "john",
                last_name : "joe",
                email : "user@email.com",
                workouts : ["workout1", "workout2"]
            },
            "2" : {
                id : "2",
                first_name : "jane",
                last_name : "joop",
                email : "joop@email.com",
                workouts : ["workout4", "workout32"]
            }
        },
    },
    workouts : {
        byId : {
            "1" : {
                id : "1",
                user_id : "1",
                date : "1/4/2020"
                distance : "1.2"
                duration : "22"
                calories : "102"
                description : "it hurts"
                route_id : "21"
                comments : "[]"
            },
            "2" : {
                id : "2",
                user_id : "1",
                date : "1/6/2020"
                distance : "1.3"
                duration : "21"
                calories : "103"
                description : "boring"
                route_id : "29"
                comments : "[8,12]"
            },
            "4" : {
                id : "4",
                user_id : "2",
                date : "2/4/2020"
                distance : null
                duration : "10"
                calories : "2"
                description : "i look good"
                route_id : null
                comments : "[7,71]"
            },
            "32" : {
                id : "32",
                user_id : "2",
                date : "2/5/2020"
                distance : "1.2"
                duration : "29"
                calories : "66"
                description : "running is ok"
                route_id : "66"
                comments : "[]"
            },
        },
    },
    routes : {
        byId : {
            "21" : {
                id : "21",
                map_name : "killer run",
                activity : "jog",
                directions : "just go",
                waypoints : "[23453245,3452345,243253245]",
                likes : "[345,349]"
            },
            "29" : {
                id : "29",
                map_name : "dance dance dance",
                activity : "skip",
                directions : "tie your shoes",
                waypoints : "[75474567,34563456,43563563456]",
                likes : "[3345,7349]"
            },
            "66" : {
                id : "66",
                map_name : "take it easy",
                activity : "slime",
                directions : "ghost busters",
                waypoints : "[2349845,9834534,4543345]",
                likes : "[]"
            }
        }
    },
     likes : {
        byId : {
            "345" : {
                id : "345",
                route_id : "21",
                user_id : "1",
            },
            "349" : {
                id : "349",
                route_id : "21",
                user_id : "2",
            },
            "345" : {
                id : "7349",
                route_id : "29",
                user_id : "2",
            },
            "345" : {
                id : "3345",
                route_id : "29",
                user_id : "1",
            },
        }
    },
     comments : {
        byId : {
            "7" : {
                id : "7",
                user_id : "21",
                response_id : "1",
                workout_id : "2",
                content : "Nice workout bro",
            },
            "8" : {
                id : "8",
                user_id : "21",
                response_id : "",
                workout_id : "4",
                content : "Where dis?",
            },
            "12" : {
                id : "12",
                user_id : "21",
                response_id : "",
                workout_id : "2",
                content : "As if",
            },
            "71" : {
                id : "71",
                user_id : "21",
                response_id : "1",
                workout_id : "4",
                content : "Not telling",
            },
        }
    }

}
