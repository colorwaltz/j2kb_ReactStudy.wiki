### 1. Axios  
서버에 요청을 보낸뒤, 결과 값을 가져다주는 라이브러리  
비동기적으로 데이터를 요청할 때 사용한다. 
#### 사용법
    (0) axios 라이브러리 설치  
        npm install axios
    (1) axios 라이브러리를 사용할 폴더 상단에 import해준다.   
        import axios from 'axios';
    (2) 데이터 요청할때 get 사용.   
        axios.get("데이터 요청할 URL주소")
#### 비동기 구문(async/await)
```javascript
async function 함수명(){
    await 비동기메서드명();
}
```
```javascript
  getMovies = async () =>{
    const {
      data:{
        data: {movies}
      }
    } = await axios.get("https://yts-proxy.nomadcoders1.now.sh/list_movies.json?sort_by=rating");
    this.setState({movies, isLoading:false});
    console.log(movies);
  }
```