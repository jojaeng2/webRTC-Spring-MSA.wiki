# webRTC v1.0 API 사용하는 방법  

## Summary  
v1.0에 추가된 로직은 채널에 입장하고, 퇴장하는 API 요청을 보내는 것이고, 이에 대한 사용법에 대해 정리한다.   

## Structure for overall logic flow  
1) 채널을 생성하고, 입장하는 로직 흐름
<img width="903" alt="image" src="https://user-images.githubusercontent.com/76645095/166870789-716ac565-c881-49b0-a087-0e15c4a11cbb.png">
    
2) 채널에서 퇴장하는 로직 흐름
<img width="886" alt="image" src="https://user-images.githubusercontent.com/76645095/166871437-d5f7a0d1-5170-4845-b5cd-300cb0ec930a.png">

## API Preview
|Method|URL|Purpose|
|:---:|:---:|:---:|
|ws|http://localhost:8080/ws-stomp|Stomp Endpoint URL|
|ws|http://localhost:8080/sub/chat/room/{channelId}|Subscription to a specific channel to receive messages.|
|ws|http://localhost:8080/pub/chat/room|Publish messages to specific channels|
|POST|http://localhost:8080/api/v1/webrtc/register|register user|
|POST|http://localhost:8080/api/v1/webrtc/authenticate|Be issued Jwt Access Token|
|POST|http://localhost:8080/api/v1/webrtc/channel|Create channel|
|POST|http://localhost:8080/api/v1/webrtc/channel/enter/{channel_id}|Enter channel|
|POST|http://localhost:8080/api/v1/webrtc/channel/exit/{channel_id}|Exit channel|

## Request and Response

> http://localhost:8080/ws-stomp  
>> Request Body  
>> ```JavaScript
>> {
>>      jwt : "jwt-token" 
>> }
>> ``` 
>> Response Body  
>> ```
>> null
>> ```  
  
> http://localhost:8080/sub/chat/room/{channelId}  
>> Request Body  
>> ```
>> null
>> ``` 
>> Response Body  
>> ```
>> null
>> ```  
  

> http://localhost:8080/pub/chat/room  
>  Situation ENTER  
>> Request Body  
>> ```JavaScript
>> {
>>     type : "ENTER",
>>     channelId : "channel_id",
>>     jwt : "jwt-access token",
>>     message : null 
>> }
>> ``` 
>> Response Body  
>> ```JavaScript
>> {
>>     type : "RENEWAL",
>>     channelId : "channel_id",
>>     senderName : "[알림] ",
>>     chatMessage : "님이 입장했습니다.",
>>     currentParticipants : userNum,
>>     users : []
>> }
>> ```  
>  Situation CHAT  
>> Request Body  
>> ```JavaScript
>> {
>>     type : "CHAT",
>>     channelId : "channel_id",
>>     jwt : "jwt-access token",
>>     message : "message" 
>> }
>> ``` 
>> Response Body  
>> ```JavaScript
>> {
>>     type : "CHAT",
>>     channelId : "channel_id",
>>     senderName : "username",
>>     chatMessage : "message",
>>     currentParticipants : userNum,
>>     users : []
>> }
>> ```  
>  Situation EXIT  
>> Request Body  
>> ```JavaScript
>> {
>>     type : "EXIT",
>>     channelId : "channel_id",
>>     jwt : "jwt-access token",
>>     message : "null" 
>> }
>> ``` 
>> Response Body  
>> ```JavaScript
>> {
>>     type : "RENEWAL",
>>     channelId : "channel_id",
>>     senderName : "[알림]",
>>     chatMessage : "님이 퇴장했습니다.",
>>     currentParticipants : userNum,
>>     users : []
>> }
>> ```   
  
## 사용법 예시  
    스프링 서버를 껐다 켤때마다의 순서 
> 스프링 서버를 먼저 시작한다.
>> <img width="1366" alt="image" src="https://user-images.githubusercontent.com/76645095/163328385-e9c1d348-7533-4872-9c01-2d305616a43c.png"> 
  
> 유저를 생성한다.
>> <img width="1015" alt="image" src="https://user-images.githubusercontent.com/76645095/165495648-1d7fa864-7e47-4995-bd11-50a320cd7adf.png"> 
>> 
>> Request URL
>> ```
>> http://localhost:8080/api/v1/webrtc/register
>> ```
>> Request Body Example
>> ```JavaScript
>> {
>>    "nickname" : "user",
>>    "password" : "user"
>> }
>>```
>> Response Body Example
>> ```JavaScript
>> {
>>    "id": "0df06625-ae43-44f1-a8b0-cf59d781acb0",
>>    "created_at": null,
>>    "updated_at": null,
>>    "email": null,
>>   "password": "$2a$10$rZc38bL1.6TLk.AYb6zp/OBq8quqsgyJdGgJkCyVVe7OFrbUIO9S.",
>>    "birthdate": null,
>>    "phone_number": null,
>>    "school": null,
>>    "company": null,
>>    "nickname": "user",
>>    "nickname_expire_at": null
>> }
>>```

> JWT Access token을 발급받는다.  
>> ![image](https://user-images.githubusercontent.com/76645095/165495907-19020122-05bc-486f-9896-bd439550d640.png)
>> Request URL
>> ```
>> http://localhost:8080/api/v1/webrtc/authenticate
>> ```
>> Request Body Example
>> ```JavaScript
>> {
>>    "nickname" : "user",
>>    "password" : "user"
>> }
>> ```
>> Response Body Example
>> ```JavaScript
>> {
>>     "jwttoken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiZXhwIjoxNjUxMDcyMjU2LCJpYXQiOjE2NTEwNTQyNTZ9.zNLPBDKKK2v5uDG3mQE_sNjMEGrgDzM2ds0-_Pm08PcnoI6z2RfDBqKql0bV7ra57ynLAPmrY8i8JC04OwIgKw"
>> }
>> ```
> 채널을 생성한다.
>> <img width="1010" alt="image" src="https://user-images.githubusercontent.com/76645095/165496715-756df71d-a3c9-4aad-afa1-20d527cc934a.png">

>> Request URL
>> ```
>> localhost:8080/api/v1/webrtc/channel
>> ```
>> Request Body Example
>> ```JavaScript
>> {
>>    "channelName" : "E",
>>    "limitParticipants" : 15,
>>    "hashTags" : ["hello", "나도", "다니고싶다"]
>> }
>> ```
>> request header에 Jwt Access token을 넣는다.
>> <img width="1011" alt="image" src="https://user-images.githubusercontent.com/76645095/165496994-e30084cb-51f7-4269-b079-1434fb46f9e4.png">  
>> Response Body Example
>> ```JavaScript
>> {
>>    "type": "SUCCESS",
>>    "channelName": "E",
>>    "limitParticipants": 15,
>>    "currentParticipants": 1,
>>    "timeToLive": 86400
>> }
>> ```
> jwt access token과 channelId를 프론트 코드에서 업데이트한다.
>> ```JavaScript
>>    const connect =()=>{
>>        let Sock = new SockJS('http://localhost:8080/ws-stomp');
>>        stompClient = over(Sock);
>>        stompClient.connect({jwt : "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiZXhwIjoxNjUxMDcyODQ4LCJpYXQiOjE2NTEwNTQ4NDh9.-vUBaZXdJJvCLe95DeBBfZRcvX7V3Zv8QD3SUX_qx7VtwYrUS7Q9ILb28LMQPQF8FdZFAK1qfcW6AsnS5bDoiw", username : "user"}, onConnected, onError);
>>        console.log(stompClient);
>>    }
>>
>>    const onConnected = () => {
>>        setUserData({...userData,"connected": true});
>>        stompClient.subscribe('/sub/chat/room/' + "291e3ac0-d01a-4c2d-9a76-a64e3f9b0101", onMessageReceived);
>>        
>>      userJoin();
>>
>>    }
>>    const userJoin=()=>{
>>          var chatMessage = {
>>            type:"ENTER",
>>            channelId : "291e3ac0-d01a-4c2d-9a76-a64e3f9b0101",
>>            senderName : userData.username,
>>            message : "Enter" + userData.username,
>>          };
>>          stompClient.send("/pub/chat/room", {jwt : "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiZXhwIjoxNjUxMDcyODQ4LCJpYXQiOjE2NTEwNTQ4NDh9.-vUBaZXdJJvCLe95DeBBfZRcvX7V3Zv8QD3SUX_qx7VtwYrUS7Q9ILb28LMQPQF8FdZFAK1qfcW6AsnS5bDoiw", username : "user"}, JSON.stringify(chatMessage));
>>    }
>>
>>    const onError = (err) => {
>>        console.log(err);
>>        
>>    }
>>
>>    const handleMessage =(event)=>{
>>        const {value}=event.target;
>>        setUserData({...userData,"message": value});
>>    }
>>    const sendValue=()=>{
>>            if (stompClient) {
>>              var chatMessage = {
>>                type: "CHAT",
>>                channelId: "291e3ac0-d01a-4c2d-9a76-a64e3f9b0101",
>>                senderName: userData.username,
>>                message:userData.message
>>              };
>>              console.log(chatMessage);
>>              stompClient.send("/pub/chat/room", {jwt : "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyIiwiZXhwIjoxNjUxMDY0MTY4LCJpYXQiOjE2NTEwNDYxNjh9.5OhDgCnkkeq685FjTeIhkZ-wBSP-vnIy1bLz-Pnb4v78DR5ZDiWab0WKbu6935gIYuUbrKCDO0LgJjf29C0Sjw", username : "user"}, JSON.stringify(chatMessage));
>>              setUserData({...userData,"message": ""});
>>            }
>>    }
>> }
>> ```
> 등록한 user name을 input box에 넣는다.
>> <img width="1054" alt="image" src="https://user-images.githubusercontent.com/76645095/165498564-99a35ef1-3d49-4675-a98b-1c8ba872dd76.png">

> Network tab을 열어 socket Message를 받아오는 것을 확인한다.
>> <img width="765" alt="image" src="https://user-images.githubusercontent.com/76645095/165498569-bd3d1861-9e8a-4ca1-a2b8-f0c4e480be66.png">
>>  

