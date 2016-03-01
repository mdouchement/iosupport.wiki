Example:
```
$ tsvsorter sort -h
NAME:
   tsvsorter sort - sort a TSV

USAGE:
   tsvsorter sort [command options] [arguments...]

OPTIONS:
   -f, --fields 	Ordered list of columns name to be sorted (pattern: 'col5,col4')
   -s, --separator 	The TSV delimiter
   -H, --header		The TSV has an header
   -i, --input 		Input TSV path
   -o, --output 	Output TSV path
   
$ tsvsorter sort -i /home/fragan/tmp/OneGigaFile.csv -s=',' -H -f 'id' -o /home/fragan/tmp/OneGigaFile_GS.csv
Openning file...
Scanner and indexer initialization
Initialization took 35.584µs

Analyzing...
Analyze took 29.408401886s

Sorting...
Sort took 9.456277533s

Transfering...
Transfer took 7.677697338s

Total time 47.256417448s
```

Create and compile the following code:
```go
package main

import (
	"fmt"
	"os"
	"strings"
	"time"

	"github.com/codegangsta/cli"
	"github.com/mdouchement/iosupport"
)

func main() {
	app := cli.NewApp()
	app.Name = "TSV sorter"
	app.Version = "0.0.1"
	app.Author = "mdouchement"
	app.Usage = "Usage:"

	commands(app)

	err := app.Run(os.Args)
	check(err)
}

func commands(app *cli.App) {
	app.Commands = []cli.Command{
		sortCommand,
	}
}

var sortCommand = cli.Command{
	Name:      "sort",
	ShortName: "s",
	Usage:     "sort a TSV",
	Action:    checkAction,
	Flags:     checkFlags,
}

var checkFlags = []cli.Flag{
	cli.StringFlag{
		Name:  "f, fields",
		Usage: "Ordered list of columns name to be sorted (pattern: 'col5,col4')",
	},
	cli.StringFlag{
		Name:  "s, separator",
		Usage: "The TSV delimiter",
	},
	cli.BoolFlag{
		Name:  "H, header",
		Usage: "The TSV has an header",
	},
	cli.StringFlag{
		Name:  "i, input",
		Usage: "Input TSV path",
	},
	cli.StringFlag{
		Name:  "o, output",
		Usage: "Output TSV path",
	},
}

func checkAction(context *cli.Context) {
	inputPath := context.String("i")
	header := context.Bool("H")
	separator := context.String("s")
	fields := strings.Split(context.String("f"), ",")
	outputPath := context.String("o")

	start := time.Now()

	fmt.Println("Openning file...")
	ifile, err := os.Open(inputPath)
	check(err)
	defer ifile.Close()

	fmt.Println("Scanner and indexer initialization")
	sc := iosupport.NewScanner(ifile)
	indexer := iosupport.NewTsvIndexer(sc, header, separator, fields)
	elapsed := time.Since(start)
	fmt.Printf("Initialization took %s\n\n", elapsed)

	fmt.Println("Analyzing...")
	astart := time.Now()
	err = indexer.Analyze()
        check(err)
	elapsed = time.Since(astart)
	fmt.Printf("Analyze took %s\n\n", elapsed)

	fmt.Println("Sorting...")
	sstart := time.Now()
	indexer.Sort()
	elapsed = time.Since(sstart)
	fmt.Printf("Sort took %s\n\n", elapsed)

	fmt.Println("Transfering...")
	ofile, err := os.Create(outputPath)
	check(err)
	defer ofile.Close()
	tstart := time.Now()
	indexer.Transfer(ofile)
	elapsed = time.Since(tstart)
	fmt.Printf("Transfer took %s\n\n", elapsed)

	elapsed = time.Since(start)
	fmt.Printf("Total time %s\n", elapsed)
}

func check(err error) {
	if err != nil {
		panic(err)
	}
}
```