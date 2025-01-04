# websocketpp



## Install

```
git clone xxx/websocketpp
```
```
cd websocketpp
mkdir build
cd build
cmake ..
make
make install
```

## Test
### 编译并启动websocket服务端
```
cd example/echo_server
g++ -std=c++11 -o echo_server echo_server.cpp -lboost_system -lpthread -lssl -lcrypto
./echo_server
```
### 编译并启动websocket客户端
```
cd example/echo_client
g++ -std=c++11 -o echo_client echo_client.cpp -lboost_system -lpthread
./echo_client
```