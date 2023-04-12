# Running a program
At the command line in the same directory as your code enter “go run main.go”
If your code has more than one file then enter “go run *.go” 
The compiler will find the func main and start there.
If you are using modules and have put code into directories then in the root directory of the project enter "go run /path/to/main *.go" (replace /path/to/main with the actual path in this project it would be "go run /cmd/web *.go"

# Using modules or packages
In the program directory (where main.go is) open a terminal window and type "go mod init myprogram".  The normal convention instead of just using the name of your program is to enter the github url.  "github.com/simonwardle/mygoprogram"


