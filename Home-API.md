2020.05.09 API 스펙 회의

<br/>

## Index
- [Home API](https://github.com/BurningFriday/Flutter/wiki/Home-API/_edit#home-api)
- [VideoList API 모음](https://github.com/BurningFriday/Flutter/wiki/Home-API/_edit#video-api-%EB%AA%A8%EC%9D%8C)
- [ChannelList API](https://github.com/BurningFriday/Flutter/wiki/Home-API/_edit#channellist-api)


<br/>
<br/>


## Home API

(가제)

<br/>

### Overview

서비스 앱의 홈 화면을 구성하는 각 구좌의 노출 순서를 받아온다.

서비스 앱 구동 시 **가장 먼저** 호출한 뒤, 이후 각 구좌별로 영상을 요청한다.

Home 화면을 구성하는 구좌들은 1차 스펙 기준으로 다음과 같다.

|   name   |    type    |
|:---------|:-----------|
| 인기 영상 | HotVideo |
| 추천 영상 | ~~Editors Pick~~ -> Recommended |
| 인기 채널 | HotChannel |
| 최근 영상 | RecentlyVideo |
| 태그 기반 영상 | TagBasedVideo |



<br/>

### 1. URL

```
// TBD
GET /home
```

<br/>

### 2. Parameters

#### - Path Parameter

```
// TBD
```

#### - URL Parameter 

```
// TBD
```

#### - Data Params
none

<br/>

### 3. Simple Call

```
// TBD
```

<br/>

### 4. Response

#### - Success
```
// TBD
```


#### - Error
```
// TBD
```

<br/><br/><br/>
















## Video API 모음

(가제)

<br/>

### Overview

홈 화면 및 랭킹/검색화면 등에서, **Video List**를 가져오는 API들의 집합

API url은 각 용도별로 모두 다르지만, response는 일관성 있게 내려주어야 하므로 본 section에서 한번에 다루도록 함.

|   name   |    type    |
|:---------|:-----------|
| 인기 영상 | HotVideo |
| 추천 영상 | ~~Editors Pick~~ -> RecommendedVideo |
| 최근 영상 | RecentlyVideo |
| 태그 기반 영상 | TagBasedVideo |


### 1. URL

```
// TBD
GET /hotvideo
GET /recommendedvideo
GET /recentvideo
GET /tagbasedvideo
```

<br/>

### 2. Parameters

#### - Path Parameter

```
// TBD
```

#### - URL Parameter 

```
// TBD
```

#### - Data Params
none

<br/>

### 3. Simple Call

```
// TBD
```

<br/>

### 4. Response

#### - Success
```
// TBD
```


#### - Error
```
// TBD
```

<br/><br/><br/>













## ChannelList API




