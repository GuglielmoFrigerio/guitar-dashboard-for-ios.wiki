func MIDISendEventList(_ port: MIDIPortRef, 
                     _ dest: MIDIEndpointRef, 
                     _ evtlist: UnsafePointer<MIDIEventList>) -> OSStatus
