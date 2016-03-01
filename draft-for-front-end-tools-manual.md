1.

Error:
> events.js:85
>       throw er; // Unhandled 'error' event
>             ^
> Error: EACCES, open '/home/denis/WEB/Eclipse/workspace/BlackJack/Application/BlackJack/servletBlackJack/WebContent/production/styles/main.css'
>     at Error (native)

Solution: in folder `WebContent` - `sudo chmod 777 production/**/**`

2.

When trying to touch file
Error:
> touch: cannot touch ‘spec/test.js’: Permission denied

Solution: in folder `WebContent` - `sudo chmod 777 spec`

Change permissions for all subdirectories and files: `sudo chmod -R 777 *`