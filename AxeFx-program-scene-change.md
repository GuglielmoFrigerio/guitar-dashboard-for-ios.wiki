// to change the program
bankNumber = program / 128
patchNumber = program % 128

auto controlChangeMessage = juce::MidiMessage::controllerEvent(midiChannel, 0, bankNumber);
m_midiOutPortPtr->sendMessageNow(controlChangeMessage);

auto programChangeMsg = juce::MidiMessage::programChange(midiChannel, patchNumber);
m_midiOutPortPtr->sendMessageNow(programChangeMsg);

// to change the scene
auto controlChangeMessage = juce::MidiMessage::controllerEvent(midiChannel, 34, programChange.sceneNumber - 1);
m_midiOutPortPtr->sendMessageNow(controlChangeMessage);
