# Quick Start

## Downloading and Running
You can find pre-compiled versions of chainsaw in the [releases section](https://github.com/countercept/chainsaw/releases) of this Github repo, or you can clone the repo (and the submodules) by running:
 `git clone --recurse-submodules https://github.com/countercept/chainsaw.git`

You can then compile the code yourself by running:  `cargo build --release`. Once the build has finished, you will find a copy of the compiled binary in the target/release folder.

**Make sure to build with the `--release` flag as this will ensure significantly faster execution time.**

If you want to quickly see what Chainsaw looks like when it runs, you can use the command:
```
./chainsaw hunt evtx_attack_samples/ -s sigma_rules/ --mapping mappings/sigma-event-logs.yml
```
## EDR and AV Warnings

When downloading and running chainsaw you may find that your local EDR / AntiVirus engine detects Chainsaw as malicious. You can see examples of this in the following Github issues: [Example1](https://github.com/countercept/chainsaw/issues/12), [Example2](https://github.com/countercept/chainsaw/issues/47).

These warnings are typically due to the example event logs and/or Sigma rules which contain references to malicious strings (e.g. "mimikatz"). We have also seen instances where the Chainsaw binary has been detected by a small subset of Anti-Virus engines likely due to some form of heuristics detection.

# Searching

	USAGE:
	    chainsaw search [FLAGS] [OPTIONS] <pattern> [--] [path]...

	FLAGS:
	    -h, --help            Prints help information
	    -i, --ignore-case     Ignore the case when searching patterns
	        --json            Print the output in json format
	        --load-unknown    Allow chainsaw to try and load files it cannot identify
	        --local           Output the timestamp using the local machine's timestamp
	    -q                    Supress informational output
	        --skip-errors     Continue to search when an error is encountered
	    -V, --version         Prints version information

	OPTIONS:
	        --extension <extension>...    Only search through files with the provided extension
	        --from <from>                 The timestamp to search from. Drops any documents older than the value provided
	    -o, --output <output>             The file to output to
	    -e, --regexp <regexp>...          A regular expressions (RegEx) pattern to search for
	    -t, --tau <tau>...                Tau expressions to search with
	        --timestamp <timestamp>       The field that contains the timestamp
	        --timezone <timezone>         Output the timestamp using the timezone provided
	        --to <to>                     The timestamp to search up to. Drops any documents newer than the value provided

	ARGS:
	    <pattern>    A pattern to search for
	    <path>...    The paths containing event logs to load and hunt through


 *Search all .evtx files for the case-insensitive string "mimikatz"*

    ./chainsaw search mimikatz -i evtx_attack_samples/

 *Search all .evtx files for powershell script block events (Event ID 4014)*

    ./chainsaw search -t 'Event.System.EventID: =4104' evtx_attack_samples/

   *Search a specific evtx log for logon events, with a matching regex pattern, output in JSON format*

    ./chainsaw search -e "DC[0-9].insecurebank.local" evtx_attack_samples --json

# Hunting

	USAGE:
		    chainsaw hunt [FLAGS] [OPTIONS] <rules> [--] [path]...

	FLAGS:
	        --csv             Print the output in csv format
	        --full            Print the full values for the tabular output
	    -h, --help            Prints help information
	        --json            Print the output in json format
	        --load-unknown    Allow chainsaw to try and load files it cannot identify
	        --local           Output the timestamp using the local machine's timestamp
	        --log             Print the output in log like format
	        --metadata        Display additional metadata in the tablar output
	    -q                    Supress informational output
	        --skip-errors     Continue to hunt when an error is encountered
	    -V, --version         Prints version information

	OPTIONS:
	        --column-width <column-width>    Set the column width for the tabular output
	        --extension <extension>...       Only hunt through files with the provided extension
	        --from <from>                    The timestamp to hunt from. Drops any documents older than the value provided
	        --kind <kind>...                 Restrict loaded rules to specified kinds
	        --level <level>...               Restrict loaded rules to specified levels
	    -m, --mapping <mapping>...           A mapping file to tell Chainsaw how to use third-party rules
	    -o, --output <output>                The file/directory to output to
	    -r, --rule <rule>...                 A path containing additional rules to hunt with
	    -s, --sigma <sigma>...               A path containing Sigma rules to hunt with
	        --status <status>...             Restrict loaded rules to specified statuses
	        --timezone <timezone>            Output the timestamp using the timezone provided
	        --to <to>                        The timestamp to hunt up to. Drops any documents newer than the value provided

	ARGS:
	    <rules>      The path to a collection of rules to use for hunting
	    <path>...    The paths containing event logs to load and hunt through

   *Hunt through all evtx files using Sigma rules for detection logic*

    ./chainsaw hunt evtx_attack_samples/ -s sigma_rules/ --mapping mappings/sigma-event-logs.yml

   *Hunt through all evtx files using Sigma rules and Chainsaw rules for detection logic and output in CSV format to the results folder*

    ./chainsaw hunt evtx_attack_samples/ -s sigma_rules/ --mapping mappings/sigma-event-logs.yml -r rules/ --csv --output results

   *Hunt through all evtx files using Sigma rules for detection logic, only search between specific timestamps, and output the results in JSON format*

     ./chainsaw hunt evtx_attack_samples/ -s sigma_rules --mapping mappings/sigma-event-logs.yml --from "2019-03-17T19:09:39" --to "2019-03-17T19:09:50" --json

# Output Options