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