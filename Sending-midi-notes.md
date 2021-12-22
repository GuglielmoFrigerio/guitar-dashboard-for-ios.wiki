to send midi packets:
func MIDISendEventList(_ port: MIDIPortRef, 
                     _ dest: MIDIEndpointRef, 
                     _ evtlist: UnsafePointer<MIDIEventList>) -> OSStatus

to obtain MIDIPortRef:
func MIDIOutputPortCreate(_ client: MIDIClientRef, 
                        _ portName: CFString, 
                        _ outPort: UnsafeMutablePointer<MIDIPortRef>) -> OSStatus

to obtain a MIDIEndpointRef:
func MIDIGetDestination(_ destIndex0: Int) -> MIDIEndpointRef
