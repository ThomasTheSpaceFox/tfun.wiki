info on first 4 lines of script:
1: shabang line, ignored by tfun.
2: plain text name of the tfun program.
3: author of the tfun program
4: exact media directory name (if `sampletfun.sh` is in `/sample/path` and the media directory is `sample`
then the path to the media directory would be: `/sample/path/sample`
actual commands start on line 5

**TEXT**     
start command: `TEXT`     
end command: `END-TEXT`      
usage: prints lines between it's start and end command       
example:      
`TEXT`      
`your text here!`      
`END-TEXT`      
output would be: `your text here!`      
**TXT-ART**      
start command: `TXT-ART`     
end command: `END-TXT-ART`      
usage: prints lines between it's start and end command       
output same as "TEXT" command but TXT-ART is intended to prevent a possible speech support from "reading" text art


"to be completed"