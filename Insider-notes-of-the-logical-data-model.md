* std::strings in VSignal+WSignal: circle of \#includes HS needs VS and VS needs HS =(  -->should work with this workaround 
* No locking for BÜs: would require more sofisticated implementation for deleteFS, at the same time BU::setFreigabe() has to be set manually
* No locking for VS, because of VSignal:setV_status(): one can change this either when using this method manually
* check signal-slot connections and create them properly --> maybe there is a chance to do this automatically
* the emit function is called at the end of HS::setFahrt(WSignal*): that is for the connection to Stellwerkstechnik, but (=stellwerkstec) signals the main signal as permitted route instead of signalling as a shunting signal, maybe this is not important, but check it again
* deleteFS [only HS part] deletes the route memory, memory items, but after a short time getZiel is called again although there is no existing memory anymore --> it is hopefully save
* release Speicher and process Speicher: normally the programm follws the emit command and setting the route memory to the current route required in evaluateFreigabe in setB_status directly a boolean return value of (before; emit release Speicher in evaluateFreigabe counter == 2 --> status=new status part was not executed and the programm followed processSpeicher and setting the memory route as current route resulted in a not unlocked segment
* Stellwerkstechnik hat nur dann den richtigen WSignalstatus, wenn es sich um eine FS WS->WS handelt, dann wird stellwerkstec für zugpassiert gebraucht, in anderen Fällen nicht (wirkung eher als Vsignal)
