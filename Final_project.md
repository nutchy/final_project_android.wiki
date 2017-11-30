# Feature
- Login by Facebook Account
- แสดงรายการหนังที่ดึงได้จาก API
- ให้คะแนนหนังที่ชื่นชอบ
- แสดงความคิดเห็นในหนังเรื่องที่ต้องการ
- เพิ่มหนังที่ชอบเป็นรายการโปรด"


# User Interface


# API
## 1. Facebook SDK



## 2. The Movie Database Api
```xml
   BASE_URL: "https://api.themoviedb.org/"
```

- ดึงรายการภาพยนต์ที่กำลังจะเข้าโรง
```
GET /movie/upcoming
https://api.themoviedb.org/3/movie/upcoming?api_key=<<api_key>>

Parameter : -
```
``` json
{
  "results": [
    {
      "vote_count": 541,
      "id": 440021,
      "video": false,
      "vote_average": 6.4,
      "title": "Happy Death Day",
      "popularity": 527.981098,
      "poster_path": "/cTaEIUYTt52ooq9quVbAQ7NpGwo.jpg",
      "original_language": "en",
      "original_title": "Happy Death Day",
      "genre_ids": [
        27
      ],
      "backdrop_path": "/eGx5OfOdvM0gkHdmkLe3hcJuEIT.jpg",
      "adult": false,
      "overview": "A college student relives the day of her murder over and over again as she tries to discover her killer's identity.",
      "release_date": "2017-10-12"
    },
    {
      "vote_count": 336,
      "id": 298250,
      "video": false,
      "vote_average": 5.9,
      "title": "Jigsaw",
      "popularity": 495.481667,
      "poster_path": "/zUbUtxiTdEgWnkXY945gtYYqBZ1.jpg",
      "original_language": "en",
      "original_title": "Jigsaw",
      "genre_ids": [
        27,
        53
      ],
      "backdrop_path": "/ytKpFaLMpFWnuSXStz1GHrtTt6R.jpg",
      "adult": false,
      "overview": "Dead bodies begin to turn up all over the city, each meeting their demise in a variety of grisly ways. All investigations begin to point the finger at deceased killer John Kramer.",
      "release_date": "2017-10-20"
    },
    {
      "vote_count": 165,
      "id": 419680,
      "video": false,
      "vote_average": 5.5,
      "title": "Daddy's Home 2",
      "popularity": 357.44399,
      "poster_path": "/rF2IoKL0IFmumEXQFUuB8LajTYP.jpg",
      "original_language": "en",
      "original_title": "Daddy's Home 2",
      "genre_ids": [
        18,
        35
      ],
      "backdrop_path": "/lMDyuHzBhx3zNAv48vYzmgcJCCD.jpg",
      "adult": false,
      "overview": "Brad and Dusty must deal with their intrusive fathers during the holidays.",
      "release_date": "2017-11-09"
    },
    {
      "vote_count": 287,
      "id": 392044,
      "video": false,
      "vote_average": 6.5,
      "title": "Murder on the Orient Express",
      "popularity": 327.21878,
      "poster_path": "/iBlfxlw8qwtUS0R8YjIU7JtM6LM.jpg",
      "original_language": "en",
      "original_title": "Murder on the Orient Express",
      "genre_ids": [
        80,
        18,
        9648
      ],
      "backdrop_path": "/tvKcA4OFUiZkNeTJmmTkNqKHMMg.jpg",
      "adult": false,
      "overview": "Genius Belgian detective Hercule Poirot investigates the murder of an American tycoon aboard the Orient Express train.",
      "release_date": "2017-11-03"
    },
    {
      "vote_count": 234,
      "id": 372343,
      "video": false,
      "vote_average": 4.9,
      "title": "The Snowman",
      "popularity": 285.463901,
      "poster_path": "/bQHgpTVsAWjNQWS0frsl7DlzLX1.jpg",
      "original_language": "en",
      "original_title": "The Snowman",
      "genre_ids": [
        80,
        18,
        27,
        9648,
        53
      ],
      "backdrop_path": "/tAg6KUBANIVbYUpTHy5oKibhhw3.jpg",
      "adult": false,
      "overview": "Detective Harry Hole investigates the disappearance of a woman whose pink scarf is found wrapped around an ominous looking snowman.",
      "release_date": "2017-10-12"
    },
    {
      "vote_count": 224,
      "id": 390062,
      "video": false,
      "vote_average": 5.1,
      "title": "Jungle",
      "popularity": 233.679948,
      "poster_path": "/tDgxknTVwrScxpCYyGUjXSn5NRk.jpg",
      "original_language": "en",
      "original_title": "Jungle",
      "genre_ids": [
        12,
        18,
        53
      ],
      "backdrop_path": "/go1a6YwrVTMrNNIfaRpBRp5pIzV.jpg",
      "adult": false,
      "overview": "A mysterious guide escorts an enthusiastic adventurer and his friend into the Amazon jungle, but their journey turns into a terrifying ordeal as the darkest elements of human nature and the deadliest threats of the wild force them to fight for survival.",
      "release_date": "2017-10-20"
    },
    {
      "vote_count": 51,
      "id": 395458,
      "video": false,
      "vote_average": 4.1,
      "title": "Suburbicon",
      "popularity": 188.23164,
      "poster_path": "/a3IHgSwO5jWPLcGjKqbQ7pxVGkq.jpg",
      "original_language": "en",
      "original_title": "Suburbicon",
      "genre_ids": [
        18,
        28,
        80,
        9648
      ],
      "backdrop_path": "/egHeYqgrutiRAzGGWTKp3zqUw0j.jpg",
      "adult": false,
      "overview": "A crime mystery set in the quiet family town of Suburbicon during the 1950s, where the best and worst of humanity is hilariously reflected through the deeds of seemingly ordinary people. When a home invasion turns deadly, a picture-perfect family turns to blackmail, revenge, and murder.",
      "release_date": "2017-10-26"
    },
    {
      "vote_count": 29,
      "id": 355547,
      "video": false,
      "vote_average": 4,
      "title": "The Star",
      "popularity": 172.891741,
      "poster_path": "/tEbDvivUfsCupngKIfMJJ725eAD.jpg",
      "original_language": "en",
      "original_title": "The Star",
      "genre_ids": [
        35,
        16,
        12
      ],
      "backdrop_path": "/iJ5dkwIHQnq8dfmwSLh7dpETNhi.jpg",
      "adult": false,
      "overview": "A small but brave donkey and his animal friends become the unsung heroes of the greatest story ever told, the first Christmas.",
      "release_date": "2017-11-15"
    },
    {
      "vote_count": 4,
      "id": 450322,
      "video": false,
      "vote_average": 5.8,
      "title": "The Man Who Invented Christmas",
      "popularity": 162.165872,
      "poster_path": "/qRkzRue5rTzB6PESXBJCKqROOXC.jpg",
      "original_language": "en",
      "original_title": "The Man Who Invented Christmas",
      "genre_ids": [
        18,
        36
      ],
      "backdrop_path": "/2lpHdk1ccelg5odsCmk77WqmIvT.jpg",
      "adult": false,
      "overview": "After a series his books have been flops, Charles Dickens decides to write and self-publish A Christmas Carol.",
      "release_date": "2017-11-22"
    },
    {
      "vote_count": 24,
      "id": 345923,
      "video": false,
      "vote_average": 3.1,
      "title": "All I See Is You",
      "popularity": 138.715499,
      "poster_path": "/wc9MgFWuBl3VS72w6VtiZXTgN79.jpg",
      "original_language": "en",
      "original_title": "All I See Is You",
      "genre_ids": [
        18,
        53
      ],
      "backdrop_path": "/mJHSPIvKoa1gwrdAMXWWq5utx3b.jpg",
      "adult": false,
      "overview": "A blind woman's relationship with her husband changes when she regains her sight and discovers disturbing details about themselves.",
      "release_date": "2017-08-10"
    },
    {
      "vote_count": 16,
      "id": 347629,
      "video": false,
      "vote_average": 4.7,
      "title": "Thank You for Your Service",
      "popularity": 128.9455,
      "poster_path": "/3AJfmBiEXVY7YmxRx2NSdbjuVDc.jpg",
      "original_language": "en",
      "original_title": "Thank You for Your Service",
      "genre_ids": [
        18,
        10752
      ],
      "backdrop_path": "/7KpA2BswBFHLR7yIexkuVhpAK3x.jpg",
      "adult": false,
      "overview": "A look at how Post Traumatic Stress Disorder affects American servicemen and women returning home from war.",
      "release_date": "2017-10-26"
    },
    {
      "vote_count": 153,
      "id": 354912,
      "video": false,
      "vote_average": 7.9,
      "title": "Coco",
      "popularity": 97.866353,
      "poster_path": "/xXrC5ZNQZ5igRLcPZ5Lpm8ElePx.jpg",
      "original_language": "en",
      "original_title": "Coco",
      "genre_ids": [
        10751,
        16,
        12
      ],
      "backdrop_path": "/gqk6fLXiJnuHRF3IC2sNAfnRJo6.jpg",
      "adult": false,
      "overview": "Despite his family’s baffling generations-old ban on music, Miguel dreams of becoming an accomplished musician like his idol, Ernesto de la Cruz. Desperate to prove his talent, Miguel finds himself in the stunning and colorful Land of the Dead following a mysterious chain of events. Along the way, he meets charming trickster Hector, and together, they set off on an extraordinary journey to unlock the real story behind Miguel's family history.",
      "release_date": "2017-10-27"
    },
    {
      "vote_count": 15,
      "id": 371638,
      "video": false,
      "vote_average": 7.5,
      "title": "The Disaster Artist",
      "popularity": 83.891714,
      "poster_path": "/jj84nF5vYRD0HUTowBKcrKk8hZP.jpg",
      "original_language": "en",
      "original_title": "The Disaster Artist",
      "genre_ids": [
        18,
        35,
        36
      ],
      "backdrop_path": "/bAI7aPHQcvSZXvt7L11kMJdS0Gm.jpg",
      "adult": false,
      "overview": "An aspiring actor in Hollywood meets an enigmatic stranger by the name of Tommy Wiseau, the meeting leads the actor down a path nobody could have predicted; creating the worst movie ever made.",
      "release_date": "2017-12-01"
    },
    {
      "vote_count": 1,
      "id": 429189,
      "video": false,
      "vote_average": 0,
      "title": "Wonder Wheel",
      "popularity": 71.730919,
      "poster_path": "/fPXn8SW4pa4kJErAIAJLmb3Znns.jpg",
      "original_language": "en",
      "original_title": "Wonder Wheel",
      "genre_ids": [
        18
      ],
      "backdrop_path": "/jGYeZzcAG0df2nWRLJW2CiweyyG.jpg",
      "adult": false,
      "overview": "The story of four characters whose lives intertwine amid the hustle and bustle of the Coney Island amusement park in the 1950s: Ginny, an emotionally volatile former actress now working as a waitress in a clam house; Humpty, Ginny’s rough-hewn carousel operator husband; Mickey, a handsome young lifeguard who dreams of becoming a playwright; and Carolina, Humpty’s long-estranged daughter, who is now hiding out from gangsters at her father’s apartment.",
      "release_date": "2017-12-01"
    },
    {
      "vote_count": 1,
      "id": 324562,
      "video": false,
      "vote_average": 0,
      "title": "The Tribes of Palos Verdes",
      "popularity": 70.818932,
      "poster_path": "/8w4JecmVtqcSMk4mdiHURzISsYz.jpg",
      "original_language": "en",
      "original_title": "The Tribes of Palos Verdes",
      "genre_ids": [
        18
      ],
      "backdrop_path": "/oaP6t1q2eqISHpx5tvwK7GFXtQ9.jpg",
      "adult": false,
      "overview": "When the situation at her idyllic Palos Verdes home turns volatile, young Medina attempts to surf her way to happiness.",
      "release_date": "2017-12-01"
    },
    {
      "vote_count": 0,
      "id": 181808,
      "video": false,
      "vote_average": 0,
      "title": "Star Wars: The Last Jedi",
      "popularity": 69.845767,
      "poster_path": "/xGWVjewoXnJhvxKW619cMzppJDQ.jpg",
      "original_language": "en",
      "original_title": "Star Wars: The Last Jedi",
      "genre_ids": [
        28,
        12,
        14,
        878
      ],
      "backdrop_path": "/c4Dw37VZjBmObmJw9bmt8IDwMZH.jpg",
      "adult": false,
      "overview": "Having taken her first steps into a lager world in \"Star Wars: The Force Awakens\", Rey continues her epic journey with Finn, Poe and Luke Skywalker in the next chapter of the Star Wars saga.",
      "release_date": "2017-12-13"
    },
    {
      "vote_count": 1,
      "id": 376658,
      "video": false,
      "vote_average": 0,
      "title": "Love Beats Rhymes",
      "popularity": 67.084805,
      "poster_path": "/40DTqW72Igok7ilNJ5ju6HWYhpi.jpg",
      "original_language": "en",
      "original_title": "Love Beats Rhymes",
      "genre_ids": [
        10402,
        18
      ],
      "backdrop_path": "/6rNQNJrIVSfdPUILohmbVT1sZ5I.jpg",
      "adult": false,
      "overview": "An aspiring hip-hop artist discovers the world of slam poetry.",
      "release_date": "2017-12-01"
    },
    {
      "vote_count": 35,
      "id": 406997,
      "video": false,
      "vote_average": 6.9,
      "title": "Wonder",
      "popularity": 57.108934,
      "poster_path": "/ouYgAatYH4JzIThj6FI3UYf31RI.jpg",
      "original_language": "en",
      "original_title": "Wonder",
      "genre_ids": [
        18
      ],
      "backdrop_path": "/f1Jv532UM9j6zrV2XVkHL7HyyIW.jpg",
      "adult": false,
      "overview": "Based on the New York Times bestseller, Wonder tells the inspiring and heartwarming story of August Pullman. Born with facial differences that, up until now, have prevented him from going to a mainstream school, Auggie becomes the most unlikely of heroes when he enters the local fifth grade. As his family, his new classmates, and the larger community all struggle to find their compassion and acceptance, Auggie's extraordinary journey will unite them all and prove you can't blend in when you were born to stand out.",
      "release_date": "2017-11-16"
    },
    {
      "vote_count": 1,
      "id": 398177,
      "video": false,
      "vote_average": 0,
      "title": "Just Getting Started",
      "popularity": 56.569021,
      "poster_path": "/70eVsU4nvVidEs7mpPcEcBlIpmx.jpg",
      "original_language": "en",
      "original_title": "Just Getting Started",
      "genre_ids": [
        28,
        35
      ],
      "backdrop_path": "/xbxqoukQb2lRht4gozESZw4UFlG.jpg",
      "adult": false,
      "overview": "A retired FBI agent and an ex-mob lawyer in the witness protection program having to put aside their petty rivalry on the golf course to fend off a mob hit.",
      "release_date": "2017-12-01"
    },
    {
      "vote_count": 0,
      "id": 480919,
      "video": false,
      "vote_average": 0,
      "title": "Wedding Wonderland",
      "popularity": 54.794166,
      "poster_path": "/5AEF0M6yhVUQ4fq967jfDXbA3mk.jpg",
      "original_language": "en",
      "original_title": "A Family for the Holidays",
      "genre_ids": [
        10749
      ],
      "backdrop_path": null,
      "adult": false,
      "overview": "When family conflicts arise between happy couple Hallie and Lucas on the week before their big day, their plans for a breezy wedding in the tropics take a turn and their love is tested when they are forced to put on a small town winter wedding in the snow.",
      "release_date": "2017-12-01"
    }
  ],
  "page": 1,
  "total_results": 319,
  "dates": {
    "maximum": "2017-12-23",
    "minimum": "2017-11-29"
  },
  "total_pages": 16
}
```

- ดึงรายการภาพยนต์ที่กำลังฉาย
```
GET /movie/now_playing

Parameter : 
```
``` json
{
  "results": [
    {
      "vote_count": 2070,
      "id": 284053,
      "video": false,
      "vote_average": 7.5,
      "title": "Thor: Ragnarok",
      "popularity": 743.969937,
      "poster_path": "/oSLd5GYGsiGgzDPKTwQh7wamO8t.jpg",
      "original_language": "en",
      "original_title": "Thor: Ragnarok",
      "genre_ids": [
        28,
        12,
        35,
        14,
        878
      ],
      "backdrop_path": "/5wNUJs23rT5rTBacNyf5h83AynM.jpg",
      "adult": false,
      "overview": "Thor is imprisoned on the other side of the universe and finds himself in a race against time to get back to Asgard to stop Ragnarok, the prophecy of destruction to his homeworld and the end of Asgardian civilization, at the hands of an all-powerful new threat, the ruthless Hela.",
      "release_date": "2017-10-25"
    },
    {
      "vote_count": 1082,
      "id": 141052,
      "video": false,
      "vote_average": 6.9,
      "title": "Justice League",
      "popularity": 649.745562,
      "poster_path": "/9rtrRGeRnL0JKtu9IMBWsmlmmZz.jpg",
      "original_language": "en",
      "original_title": "Justice League",
      "genre_ids": [
        28,
        12,
        14,
        878
      ],
      "backdrop_path": "/o5T8rZxoWSBMYwjsUFUqTt6uMQB.jpg",
      "adult": false,
      "overview": "Fueled by his restored faith in humanity and inspired by Superman's selfless act, Bruce Wayne and Diana Prince assemble a team of metahumans consisting of Barry Allen, Arthur Curry, and Victor Stone to face the catastrophic threat of Steppenwolf and the Parademons who are on the hunt for three Mother Boxes on Earth.",
      "release_date": "2017-11-15"
    },
    {
      "vote_count": 541,
      "id": 440021,
      "video": false,
      "vote_average": 6.4,
      "title": "Happy Death Day",
      "popularity": 527.981098,
      "poster_path": "/cTaEIUYTt52ooq9quVbAQ7NpGwo.jpg",
      "original_language": "en",
      "original_title": "Happy Death Day",
      "genre_ids": [
        27
      ],
      "backdrop_path": "/eGx5OfOdvM0gkHdmkLe3hcJuEIT.jpg",
      "adult": false,
      "overview": "A college student relives the day of her murder over and over again as she tries to discover her killer's identity.",
      "release_date": "2017-10-12"
    },
    {
      "vote_count": 336,
      "id": 298250,
      "video": false,
      "vote_average": 5.9,
      "title": "Jigsaw",
      "popularity": 495.481667,
      "poster_path": "/zUbUtxiTdEgWnkXY945gtYYqBZ1.jpg",
      "original_language": "en",
      "original_title": "Jigsaw",
      "genre_ids": [
        27,
        53
      ],
      "backdrop_path": "/ytKpFaLMpFWnuSXStz1GHrtTt6R.jpg",
      "adult": false,
      "overview": "Dead bodies begin to turn up all over the city, each meeting their demise in a variety of grisly ways. All investigations begin to point the finger at deceased killer John Kramer.",
      "release_date": "2017-10-20"
    },
    {
      "vote_count": 165,
      "id": 419680,
      "video": false,
      "vote_average": 5.5,
      "title": "Daddy's Home 2",
      "popularity": 357.44399,
      "poster_path": "/rF2IoKL0IFmumEXQFUuB8LajTYP.jpg",
      "original_language": "en",
      "original_title": "Daddy's Home 2",
      "genre_ids": [
        18,
        35
      ],
      "backdrop_path": "/lMDyuHzBhx3zNAv48vYzmgcJCCD.jpg",
      "adult": false,
      "overview": "Brad and Dusty must deal with their intrusive fathers during the holidays.",
      "release_date": "2017-11-09"
    },
    {
      "vote_count": 413,
      "id": 274855,
      "video": false,
      "vote_average": 5.7,
      "title": "Geostorm",
      "popularity": 346.945432,
      "poster_path": "/nrsx0jEaBgXq4PWo7SooSnYJTv.jpg",
      "original_language": "en",
      "original_title": "Geostorm",
      "genre_ids": [
        28,
        878,
        53
      ],
      "backdrop_path": "/lhTtnsPmEYUJB7nOaTKJzYoxJ7X.jpg",
      "adult": false,
      "overview": "Gerard Butler playing a stubborn but charming satellite designer who, when the world’s climate-controlling satellites malfunction, has to work together with his estranged brother to save the world from a man-made storm of epic proportions. A trip into space follows, while on Earth a plot to assassinate the president begins to unfold.",
      "release_date": "2017-10-13"
    },
    {
      "vote_count": 287,
      "id": 392044,
      "video": false,
      "vote_average": 6.5,
      "title": "Murder on the Orient Express",
      "popularity": 327.21878,
      "poster_path": "/iBlfxlw8qwtUS0R8YjIU7JtM6LM.jpg",
      "original_language": "en",
      "original_title": "Murder on the Orient Express",
      "genre_ids": [
        80,
        18,
        9648
      ],
      "backdrop_path": "/tvKcA4OFUiZkNeTJmmTkNqKHMMg.jpg",
      "adult": false,
      "overview": "Genius Belgian detective Hercule Poirot investigates the murder of an American tycoon aboard the Orient Express train.",
      "release_date": "2017-11-03"
    },
    {
      "vote_count": 234,
      "id": 372343,
      "video": false,
      "vote_average": 4.9,
      "title": "The Snowman",
      "popularity": 285.463901,
      "poster_path": "/bQHgpTVsAWjNQWS0frsl7DlzLX1.jpg",
      "original_language": "en",
      "original_title": "The Snowman",
      "genre_ids": [
        80,
        18,
        27,
        9648,
        53
      ],
      "backdrop_path": "/tAg6KUBANIVbYUpTHy5oKibhhw3.jpg",
      "adult": false,
      "overview": "Detective Harry Hole investigates the disappearance of a woman whose pink scarf is found wrapped around an ominous looking snowman.",
      "release_date": "2017-10-12"
    },
    {
      "vote_count": 1346,
      "id": 341013,
      "video": false,
      "vote_average": 6.1,
      "title": "Atomic Blonde",
      "popularity": 246.525348,
      "poster_path": "/kV9R5h0Yct1kR8Hf8sJ1nX0Vz4x.jpg",
      "original_language": "en",
      "original_title": "Atomic Blonde",
      "genre_ids": [
        53,
        9648,
        28
      ],
      "backdrop_path": "/lj3wkYkJGkfmDfXkKrVarSJpFD4.jpg",
      "adult": false,
      "overview": "An undercover MI6 agent is sent to Berlin during the Cold War to investigate the murder of a fellow agent and recover a missing list of double agents.",
      "release_date": "2017-07-26"
    },
    {
      "vote_count": 224,
      "id": 390062,
      "video": false,
      "vote_average": 5.1,
      "title": "Jungle",
      "popularity": 233.679948,
      "poster_path": "/tDgxknTVwrScxpCYyGUjXSn5NRk.jpg",
      "original_language": "en",
      "original_title": "Jungle",
      "genre_ids": [
        12,
        18,
        53
      ],
      "backdrop_path": "/go1a6YwrVTMrNNIfaRpBRp5pIzV.jpg",
      "adult": false,
      "overview": "A mysterious guide escorts an enthusiastic adventurer and his friend into the Amazon jungle, but their journey turns into a terrifying ordeal as the darkest elements of human nature and the deadliest threats of the wild force them to fight for survival.",
      "release_date": "2017-10-20"
    },
    {
      "vote_count": 80,
      "id": 399057,
      "video": false,
      "vote_average": 6.1,
      "title": "The Killing of a Sacred Deer",
      "popularity": 192.670505,
      "poster_path": "/e4DGlsc9g0h5AyoyvvAuIRnofN7.jpg",
      "original_language": "en",
      "original_title": "The Killing of a Sacred Deer",
      "genre_ids": [
        18,
        27,
        9648,
        53
      ],
      "backdrop_path": "/854uDv6rzbwF82jOtFe931SMrRs.jpg",
      "adult": false,
      "overview": "A teenager's attempts to bring a brilliant surgeon into his dysfunctional family take an unexpected turn.",
      "release_date": "2017-10-20"
    },
    {
      "vote_count": 51,
      "id": 395458,
      "video": false,
      "vote_average": 4.1,
      "title": "Suburbicon",
      "popularity": 188.23164,
      "poster_path": "/a3IHgSwO5jWPLcGjKqbQ7pxVGkq.jpg",
      "original_language": "en",
      "original_title": "Suburbicon",
      "genre_ids": [
        18,
        28,
        80,
        9648
      ],
      "backdrop_path": "/egHeYqgrutiRAzGGWTKp3zqUw0j.jpg",
      "adult": false,
      "overview": "A crime mystery set in the quiet family town of Suburbicon during the 1950s, where the best and worst of humanity is hilariously reflected through the deeds of seemingly ordinary people. When a home invasion turns deadly, a picture-perfect family turns to blackmail, revenge, and murder.",
      "release_date": "2017-10-26"
    },
    {
      "vote_count": 28,
      "id": 413362,
      "video": false,
      "vote_average": 4.7,
      "title": "Roman J. Israel, Esq.",
      "popularity": 185.013247,
      "poster_path": "/8e5IGlLrVjwrlDcRtzSQkXhJFWl.jpg",
      "original_language": "en",
      "original_title": "Roman J. Israel, Esq.",
      "genre_ids": [
        18
      ],
      "backdrop_path": "/sY2ttr9jdPFlTVm5gxFkRW2ELUi.jpg",
      "adult": false,
      "overview": "Hard-nosed liberal lawyer Roman J. Israel has been fighting the good fight forever while others take the credit. When his partner, the firm’s frontman, has a heart attack, Israel suddenly takes on that role. He soon discovers some unsettling truths about the firm--truths that conflict with his values of helping the poor and dispossessed--and finds himself in an existential crisis that leads to extreme actions.",
      "release_date": "2017-11-10"
    },
    {
      "vote_count": 29,
      "id": 355547,
      "video": false,
      "vote_average": 4,
      "title": "The Star",
      "popularity": 172.891741,
      "poster_path": "/tEbDvivUfsCupngKIfMJJ725eAD.jpg",
      "original_language": "en",
      "original_title": "The Star",
      "genre_ids": [
        35,
        16,
        12
      ],
      "backdrop_path": "/iJ5dkwIHQnq8dfmwSLh7dpETNhi.jpg",
      "adult": false,
      "overview": "A small but brave donkey and his animal friends become the unsung heroes of the greatest story ever told, the first Christmas.",
      "release_date": "2017-11-15"
    },
    {
      "vote_count": 4,
      "id": 450322,
      "video": false,
      "vote_average": 5.8,
      "title": "The Man Who Invented Christmas",
      "popularity": 162.165872,
      "poster_path": "/qRkzRue5rTzB6PESXBJCKqROOXC.jpg",
      "original_language": "en",
      "original_title": "The Man Who Invented Christmas",
      "genre_ids": [
        18,
        36
      ],
      "backdrop_path": "/2lpHdk1ccelg5odsCmk77WqmIvT.jpg",
      "adult": false,
      "overview": "After a series his books have been flops, Charles Dickens decides to write and self-publish A Christmas Carol.",
      "release_date": "2017-11-22"
    },
    {
      "vote_count": 191,
      "id": 459202,
      "video": false,
      "vote_average": 5.3,
      "title": "Boo 2! A Madea Halloween",
      "popularity": 156.644975,
      "poster_path": "/5nvP4etJ8ecQv8qZM08dK4BAzdK.jpg",
      "original_language": "en",
      "original_title": "Boo 2! A Madea Halloween",
      "genre_ids": [
        27,
        35
      ],
      "backdrop_path": "/78kN1a1AHxAPEh7hQhNjDQhLZ9W.jpg",
      "adult": false,
      "overview": "Madea and the gang encounter monsters, goblins and boogeymen at a haunted campground.",
      "release_date": "2017-10-20"
    },
    {
      "vote_count": 11,
      "id": 399404,
      "video": false,
      "vote_average": 3.3,
      "title": "Darkest Hour",
      "popularity": 150.726022,
      "poster_path": "/67fPL6ZaiOeM4hYqpxqV9Py8psJ.jpg",
      "original_language": "en",
      "original_title": "Darkest Hour",
      "genre_ids": [
        18,
        36,
        10752
      ],
      "backdrop_path": "/mBd56RoS8HiiLT1u0ZZAWFWSU3g.jpg",
      "adult": false,
      "overview": "A thrilling and inspiring true story begins on the eve of World War II as, within days of becoming Prime Minister of Great Britain, Winston Churchill must face one of his most turbulent and defining trials: exploring a negotiated peace treaty with Nazi Germany, or standing firm to fight for the ideals, liberty and freedom of a nation. As the unstoppable Nazi forces roll across Western Europe and the threat of invasion is imminent, and with an unprepared public, a skeptical King, and his own party plotting against him, Churchill must withstand his darkest hour, rally a nation, and attempt to change the course of world history.",
      "release_date": "2017-11-22"
    },
    {
      "vote_count": 24,
      "id": 345923,
      "video": false,
      "vote_average": 3.1,
      "title": "All I See Is You",
      "popularity": 138.715499,
      "poster_path": "/wc9MgFWuBl3VS72w6VtiZXTgN79.jpg",
      "original_language": "en",
      "original_title": "All I See Is You",
      "genre_ids": [
        18,
        53
      ],
      "backdrop_path": "/mJHSPIvKoa1gwrdAMXWWq5utx3b.jpg",
      "adult": false,
      "overview": "A blind woman's relationship with her husband changes when she regains her sight and discovers disturbing details about themselves.",
      "release_date": "2017-08-10"
    },
    {
      "vote_count": 16,
      "id": 347629,
      "video": false,
      "vote_average": 4.7,
      "title": "Thank You for Your Service",
      "popularity": 128.9455,
      "poster_path": "/3AJfmBiEXVY7YmxRx2NSdbjuVDc.jpg",
      "original_language": "en",
      "original_title": "Thank You for Your Service",
      "genre_ids": [
        18,
        10752
      ],
      "backdrop_path": "/7KpA2BswBFHLR7yIexkuVhpAK3x.jpg",
      "adult": false,
      "overview": "A look at how Post Traumatic Stress Disorder affects American servicemen and women returning home from war.",
      "release_date": "2017-10-26"
    },
    {
      "vote_count": 153,
      "id": 354912,
      "video": false,
      "vote_average": 7.9,
      "title": "Coco",
      "popularity": 97.866353,
      "poster_path": "/xXrC5ZNQZ5igRLcPZ5Lpm8ElePx.jpg",
      "original_language": "en",
      "original_title": "Coco",
      "genre_ids": [
        10751,
        16,
        12
      ],
      "backdrop_path": "/gqk6fLXiJnuHRF3IC2sNAfnRJo6.jpg",
      "adult": false,
      "overview": "Despite his family’s baffling generations-old ban on music, Miguel dreams of becoming an accomplished musician like his idol, Ernesto de la Cruz. Desperate to prove his talent, Miguel finds himself in the stunning and colorful Land of the Dead following a mysterious chain of events. Along the way, he meets charming trickster Hector, and together, they set off on an extraordinary journey to unlock the real story behind Miguel's family history.",
      "release_date": "2017-10-27"
    }
  ],
  "page": 1,
  "total_results": 1145,
  "dates": {
    "maximum": "2017-12-05",
    "minimum": "2017-10-18"
  },
  "total_pages": 58
}
```


