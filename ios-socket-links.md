# Links

http://blog.csdn.net/hamasn/article/details/7441786
 
http://www.raywenderlich.com/3932/networking-tutorial-for-ios-how-to-create-a-socket-based-iphone-app-and-server
 
http://maniacdev.com/2011/06/tutorial-building-a-simple-ios-tcp-socket-based-app-client-and-server
 
http://iphonedevsdk.com/forum/iphone-sdk-development/95365-ios-socket-connection-to-java-server.html
 
http://www.cnblogs.com/jqyp/archive/2012/01/02/2310012.html
 
http://www.cnblogs.com/goodleixiao/archive/2012/06/05/2536862.html
 
http://blog.csdn.net/kylinbl/article/details/6752703

# Codes
```
- (void) initNetworkCommunication {
	
	CFReadStreamRef readStream;
	CFWriteStreamRef writeStream;
	CFStreamCreatePairWithSocketToHost(NULL, (CFStringRef)@"10.10.121.99", 8080, &readStream, &writeStream);
	
	self.inputStream = (__bridge NSInputStream *)readStream;
	self.outputStream = (__bridge NSOutputStream *)writeStream;
	[self.inputStream setDelegate:self];
	[self.outputStream setDelegate:self];
	[self.inputStream scheduleInRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];
	[self.outputStream scheduleInRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];
	[self.inputStream open];
	[self.outputStream open];
	
}
 
- (void)stream:(NSStream *)theStream handleEvent:(NSStreamEvent)streamEvent {
    
	NSLog(@"stream event %i", streamEvent);
	
	switch (streamEvent) {
			
		case NSStreamEventOpenCompleted:
			NSLog(@"Stream opened");
			break;
		case NSStreamEventHasBytesAvailable:
            
			if (theStream == inputStream) {
				
				uint8_t buffer[1024];
				int len;
				
				while ([inputStream hasBytesAvailable]) {
					len = [inputStream read:buffer maxLength:sizeof(buffer)];
					if (len > 0) {
						
						NSString *output = [[NSString alloc] initWithBytes:buffer length:len encoding:NSASCIIStringEncoding];
						
						if (nil != output) {
                            
							NSLog(@"server said: %@", output);
							[self messageReceived:output];
							
                            NSString *response  = [NSString stringWithFormat:@"msg:%@", @"Got it"];
                            NSData *data = [[NSData alloc] initWithData:[response dataUsingEncoding:NSASCIIStringEncoding]];
                            [outputStream write:[data bytes] maxLength:[data length]];
                            
						}
					}
				}
			}
			break;
            
			
		case NSStreamEventErrorOccurred:
			
			NSLog(@"Can not connect to the host!");
			break;
			
		case NSStreamEventEndEncountered:
            
            [theStream close];
            [theStream removeFromRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];
 
            theStream = nil;
			
			break;
		default:
			NSLog(@"Unknown event");
	}
    
}
 
- (void) messageReceived:(NSString *)message {
    
    NSDictionary *userDict = [NSDictionary dictionaryWithObject:@"100"
                                                         forKey:kNotificationDataUserId];
    
    NSMutableDictionary* data = [[NSMutableDictionary alloc] init];
    [data setObject:@"你有一封新邮件" forKey:@"alert"];
    [data setObject:@"show" forKey:@"action"];
    [data setObject:userDict forKey:@"userInfo"];
    [data setObject:@(10) forKey:@"total"];
    
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(0.5 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        
        [self showNotifications:data];
        
    });
    
}
```

```
@interface ViewController : UIViewController<NSStreamDelegate>
 
@property (nonatomic, retain) NSInputStream *inputStream;
@property (nonatomic, retain) NSOutputStream *outputStream;
 
- (void) initNetworkCommunication;
 
- (void) messageReceived:(NSString *)message;
 
@end
```