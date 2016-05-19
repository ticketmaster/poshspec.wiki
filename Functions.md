Here is a list of implemented functions.

`File [-Path] <string> [-Should] <scriptblock>`

_Verify the existence of a file and optionally validate its contents with a regex pattern._

`Hotfix [-Id] <string> [-Should] <scriptblock>`

_Verify a particular Hotfix/Update is installed_

`Http [-Uri] <string> [[-Property] <string> {BaseResponse | Content | Headers | RawContent | RawContentLength | RawContentStream | StatusCode | StatusDescription}] [-Should] <scriptblock>`

_Verify a Uri returns a 200 StatusCode and optionally validate RawContent._

`Registry [-Path] <string> [[-Property] <string>] [-Should] <scriptblock>`

_Verify a registry key exists and optionally validate the value of a given property._

`Service [-Name] <String> [-Property] <String> [-Should] <ScriptBlock>`

_Verify a service is in a given state. Default is "Running"._

`TcpPort [-Address] <string> [-Port] <string> [[-Property] <string> {AllNameResolutionResults | BasicNameResolution | ComputerName | Detailed | DNSOnlyRecords | InterfaceAlias | InterfaceDescription | InterfaceIndex | IsAdmin | LLMNRNetbiosRecords | MatchingIPsecRules | NameResolutionSucceeded | NetAdapter | NetRoute | NetworkIsolationContext | PingReplyDetails | PingSucceeded | RemoteAddress | RemotePort | SourceAddress | TcpClientSocket | TcpTestSucceeded | TraceRoute}] [-Should] <scriptblock>`

_Verify that a specific TCP port is listening._

`CimObject [-ClassName] <string> [-Property] <string> [-Should] <scriptblock>`

_Verify that a CimObject exists and optionally validate the value of a given property. The function will try to parse out Namespace and Class if the Class parameter is provied in the form of `namespace\class`._
