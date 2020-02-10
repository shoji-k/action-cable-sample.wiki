```
version: "3"
services:
  rails:
    image: shojik/ruby
    volumes:
      #- /home/user/repos/actioncable-examples:/myapp
      - ./src:/myapp
    ports:
      - 1234:1234 # debug port
      - 13000:3000
      - 28080:28080
      - 6739:6739
    stdin_open: true
    tty: true
```