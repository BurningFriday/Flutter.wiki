> 2020.05.09 API spec 회의

영상 상세 화면에서 요청할 API spec에 대해 다루는 문서

<br/>


## Index

**영상 상세 화면에 진입 시 요청할 API 목록**
- [VideoEnd API](https://github.com/BurningFriday/Flutter/wiki/VideoEnd-API#videoend-api) : 영상 상세 진입 시 화면 구성에 필요한 **영상 정보**를 가져오는 API
- [Channel API](https://github.com/BurningFriday/Flutter/wiki/VideoEnd-API#channel-api) : 영상 상세 진입 시 화면 구성에 필요한 **채널 정보**를 가져오는 API
- [VideoList API](https://github.com/BurningFriday/Flutter/wiki/Home-API#video-api-%EB%AA%A8%EC%9D%8C) : 영상 상세 진입 시 화면 구성에 필요한 **관련영상/추천영상 리스트**를 가져오는 API
   - 채널 기반 관련영상
   - 영상 기반 추천영상

**영상 상세 화면에서 사용자 인터렉션으로 인해 요청이 필요한 API 목록**
- [Highlight API](https://github.com/BurningFriday/Flutter/wiki/VideoEnd-API#highlight-api) : Highlight 추가 요청 API 
- [Like API](https://github.com/BurningFriday/Flutter/wiki/VideoEnd-API#like-api) : Like 상태 변경 요청 API
- [Fan API](https://github.com/BurningFriday/Flutter/wiki/VideoEnd-API#fan-api) : Fan 상태 변경 요청 API

<br/>

## VideoEnd API 

(가제)

<br/>

### Overview

영상 상세(VideoEnd) 진입 시 화면 구성에 필요한 **영상 정보**를 가져오는 API


<br/>

### 1. URL

```
// TBD

GET /videoend
```

<br/>

### 2. Parameters

#### Path Parameter

```
// TBD
```

#### URL Parameter 

```
// TBD
```

#### Data Params
```
none
```

<br/>

### 3. Simple Call

```
// TBD
```

<br/>

### 4. Response

#### Success
```
// TBD
```

#### Error
```
// TBD

response는 다음과 같이, 재생할 영상 정보 및 좋아요/하이라이트 정보로 구성된다.
- 재생할 영상 정보
- 하이라이트 리스트 (10개)
- 좋아요 수 / 좋아요 여부
```

<br/><br/><br/>




## Channel API

(가제)

<br/>

### Overview

VideoEnd 및 ChannelEnd 진입 시 화면 구성에 필요한 **채널 정보**를 가져오는 API


<br/>

### 1. URL

```
// TBD

GET /channel
```

<br/>

### 2. Parameters

#### Path Parameter

```
// TBD
```

#### URL Parameter 

```
// TBD
```

#### Data Params
```
none
```

<br/>

### 3. Simple Call

```
// TBD
```

<br/>

### 4. Response

#### Success
```
// TBD
```

#### Error
```
// TBD

response는 다음과 같이, 채널 정보 및 팬 정보로 구성된다
- 채널 정보 (채널명/profileImage/...)
- 팬 수 / 팬 여부
```


