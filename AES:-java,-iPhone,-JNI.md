### Java
```

   /**
     * 加密
     *
     * @param content 需要加密的内容
     * @return
     */
    public static String encrypt(String content) {

        try {

            Cipher cipher = Cipher.getInstance("AES/CBC/NoPadding");
            int blockSize = cipher.getBlockSize();
            System.out.println(blockSize);
            SecretKeySpec keyspec = new SecretKeySpec(fullZore(SaltSuffix, blockSize), "AES");
            IvParameterSpec ivspec = new IvParameterSpec(fullZore(IvSuffix, blockSize));
            cipher.init(Cipher.ENCRYPT_MODE, keyspec, ivspec);
            byte[] encrypted = cipher.doFinal(fullZore(content, blockSize));
            return Hex.encodeHexString(encrypted).trim();
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }

    }

    /**解密
     * @param content  待解密内容
     * @return
     */
    public static String decrypt(String content) {

        try {
            Cipher cipher = Cipher.getInstance("AES/CBC/NoPadding");
            int blockSize = cipher.getBlockSize();
            SecretKeySpec keyspec = new SecretKeySpec(fullZore(SaltSuffix, blockSize), "AES");
            IvParameterSpec ivspec = new IvParameterSpec(fullZore(IvSuffix, blockSize));
            cipher.init(Cipher.DECRYPT_MODE, keyspec, ivspec);

            byte[] data = Hex.decodeHex(content.toCharArray());
            byte[] decrypted = cipher.doFinal(data);

            return new String(decrypted, "UTF-8").trim();

        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }

        
    }

```


### iOS

```

+ (NSString*)dataHex:(NSData *)data{
    /* Returns hexadecimal string of NSData. Empty string if data is empty.   */
    const unsigned char *dataBuffer = (const unsigned char *)[data bytes];
    if (!dataBuffer){
        return [NSString string];
    }
    
    NSUInteger          dataLength  = [data length];
    NSMutableString     *hexString  = [NSMutableString stringWithCapacity:(dataLength * 2)];
    
    for (int i = 0; i < dataLength; ++i){
        [hexString appendFormat:@"%02x", (unsigned int)dataBuffer[i]];
    }
    //LOG(@"hexString: %@", hexString);
    return [NSString stringWithString:hexString];
}

+ (NSString*)aes128Encrypt:(NSString*)text salt:(NSString*)salt iv:(NSString *)iv{
    
    char keyPtr[kCCKeySizeAES128+1];
    memset(keyPtr, 0, sizeof(keyPtr));
    [salt getCString:keyPtr maxLength:sizeof(keyPtr) encoding:NSUTF8StringEncoding];
    
    char ivPtr[kCCBlockSizeAES128+1];
    memset(ivPtr, 0, sizeof(ivPtr));
    [iv getCString:ivPtr maxLength:sizeof(ivPtr) encoding:NSUTF8StringEncoding];
    
    NSData* data = [text dataUsingEncoding:NSUTF8StringEncoding];
    NSUInteger dataLength = [data length];
    
    int diff = kCCKeySizeAES128 - (dataLength % kCCKeySizeAES128);
    int newSize = 0;
    
    if(diff > 0)
    {
        newSize = dataLength + diff;
    }
    
    // padding
    char dataPtr[newSize];
    memcpy(dataPtr, [data bytes], [data length]);
    for(int i = 0; i < diff; i++)
    {
        dataPtr[i + dataLength] = 0x00;
    }
    
    size_t bufferSize = newSize + kCCBlockSizeAES128;
    void *buffer = malloc(bufferSize);
    memset(buffer, 0, bufferSize);
    
    size_t numBytesCrypted = 0;
    
    CCCryptorStatus cryptStatus = CCCrypt(kCCEncrypt,
                                          kCCAlgorithmAES,
                                          0x0000,  //no padding
                                          keyPtr,
                                          kCCKeySizeAES128,
                                          ivPtr,
                                          dataPtr,
                                          sizeof(dataPtr),
                                          buffer,
                                          bufferSize,
                                          &numBytesCrypted);
    
    if (cryptStatus == kCCSuccess) {
        NSData *resultData = [NSData dataWithBytesNoCopy:buffer length:numBytesCrypted];
        return [self dataHex:resultData];
    }
    free(buffer);
    return nil;
}

static NSString* digits = @"0123456789abcdef";

+ (int)hexInt:(char)c{
    for (int i=0; i<16; i++) {
        if ([digits characterAtIndex:i] == c) {
            return i;
        }
    }
    return -1;
}

+ (NSData*)hexDecode:(NSData*)tmp{
    //hex to char
    char raw[tmp.length];
    unsigned char encrypted[tmp.length/2];
    
    [tmp getBytes:raw length:tmp.length];
    for (int i=0, j=0; i<tmp.length/2; i++) {
        
        char c0 = raw[j];
        j += 1;
        char c1 = raw[j];
        j += 1;
        
        int f = [self hexInt:c0] << 4;
        f = f | [self hexInt:c1];
        
        encrypted[i] = f & 0xFF;
    }
    //
    tmp = [NSData dataWithBytes:encrypted length:tmp.length/2];
    return tmp;
}

+ (NSString*)aes128Decrypt:(NSString*)text salt:(NSString*)salt iv:(NSString *)iv{
    
    NSData* data = [text dataUsingEncoding:NSASCIIStringEncoding];
    //hex to char
    data = [self hexDecode:data];
    
    char keyPtr[kCCKeySizeAES128 + 1];
    memset(keyPtr, 0, sizeof(keyPtr));
    [salt getCString:keyPtr maxLength:sizeof(keyPtr) encoding:NSUTF8StringEncoding];
    
    char ivPtr[kCCBlockSizeAES128 + 1];
    memset(ivPtr, 0, sizeof(ivPtr));
    [iv getCString:ivPtr maxLength:sizeof(ivPtr) encoding:NSUTF8StringEncoding];
    
    NSUInteger dataLength = [data length];
    size_t bufferSize = dataLength + kCCBlockSizeAES128;
    void *buffer = malloc(bufferSize);
    
    size_t numBytesCrypted = 0;
    CCCryptorStatus cryptStatus = CCCrypt(kCCDecrypt,
                                          kCCAlgorithmAES128,
                                          0x0000,
                                          keyPtr,
                                          kCCBlockSizeAES128,
                                          ivPtr,
                                          [data bytes],
                                          dataLength,
                                          buffer,
                                          bufferSize,
                                          &numBytesCrypted);
    
    if (cryptStatus == kCCSuccess) {
        NSData *resultData = [NSData dataWithBytesNoCopy:buffer length:numBytesCrypted];
        return [[NSString alloc] initWithData:resultData encoding:NSUTF8StringEncoding];
    }
    
    free(buffer);
    return nil;
    
}


```

### JNI OpenSSL

```



```