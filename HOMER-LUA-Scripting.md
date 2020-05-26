# HOMER LUA Scripting
One of the major


## Requirements
* heplify-version git
* liblua5.1-dev

## Configuration

### Heplify-Server
##### TOML
Enable scripting and configure your entrypoint lua script:
```
ScriptEnable   = true
ScriptFile     = "lua/heplify.lua"
```
##### Script
The is the default script executed
```
-- this function will be executed first
function init()

	local protoType = HEP.api.getHEPProtoType()

	-- Check if we have SIP payload 
	if protoType ~= 1 then
		return
	end

	-- get All SIP parsed variables FromUser, ToUser, CallID
	local variables = HEP.api.getParsedVariables()
	-- original SIP message Payload
	local raw = HEP.api.getRawMessage()

	--[[ "applyHeader":        dec.applyHeader,
		"logData":            dec.logData,
		"setCustomHeaders":   dec.setCustomHeaders,
		"getParsedVariables": dec.getParsedVariables,
		"getHEPProtoType":    dec.getHEPProtoType,
		"getHEPSrcIP":        dec.getHEPSrcIP,
		"getHEPSrcPort":      dec.getHEPSrcPort,
		"getHEPDstIP":        dec.getHEPDstIP,
		"getHEPDstPort":      dec.getHEPDstPort,
		"getHEPTimeSeconds":  dec.getHEPTimeSeconds,
		"getHEPTimeUseconds": dec.getHEPTimeUseconds,
		"getHEPObject":       dec.getHEPObject,
		"getRawMessage":      dec.getRawMessage,
		"print":              fmt.Println,
	--]]

	-- HEP.api.logData("ERROR", "check:", raw)
	-- HEP.api.logData("DEBUG", "data", variables)

	-- Create lua table 
	local headers = {}
        -- Attach a custom tag/header
	headers["X-test"] = "Super TEST Header"


	-- Extract CSEQ using regex and store to headers array
	local name, value = raw:match("(CSeq):%s+(.-)\n")

	if name == "CSeq" then
		headers[name] = value
	end

        -- attach to HEP message
	HEP.api.setCustomHeaders(headers)
	
	-- Modify or Anonymize any header and value . I.e. FromUser, "tester", X-CID
	-- Or replace full SIP messsage (RAW)
	-- HEP.api.applyHeader("RAW", "SIP 2/0")

	return 

end
```


----


### Standard Header List
The following headers can be directly manipulated. For custom extractions, use Regex against the RAW header.
```
        case header == "Via":
	case header == "FromUser":
	case header == "FromHost":
	case header == "FromTag":
	case header == "ToUser":
	case header == "ToHost":
	case header == "ToTag":
	case header == "Call-ID":
	case header == "X-CID":
	case header == "ContactUser":
	case header == "ContactHost":
	case header == "User-Agent":
	case header == "Server":
	case header == "AuthorizationUsername":
	case header == "Proxy-AuthorizationUsername":
	case header == "PAIUser":
	case header == "PAIHost":
	case header == "RAW":
``