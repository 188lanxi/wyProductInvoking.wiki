
## 对接前请详细阅读以下信息

### 接口地址
测试环境：https://lanxi.188lanxi.com/wyproduct/test/api/

测试环境参数如下：

| 参数名    | 参数值                           | 备注                                               |
| --------- | -------------------------------- | -------------------------------------------------- |
| appKey    | 8e35bcf2ebfccaa9d3d07905eaf0a7f1 |                                                    |
| channelId | 10001                            |                                                    |
| privateKey|                                  | 该参数为非对称加密秘钥私钥，生产环境自己生成，妥善保管  |
| publicKey |                                  | 该参数为非对称加密秘钥公钥，生产环境自己生成提供给我方  |

生产环境地址：http://120.132.14.59:8181/wyproduct/api/
### 传参说明
1. 接口只接受post请求。
2. 参数除appKey、channelId、sign以外都要经过加密才可发起请求，加密方法如下。

### 签名规则
输入参数值（除sign外）参照字母排序拼接，拼接成key=value的字符串形式最后对上述值取md5 32位加密

### 加密方法

import org.apache.commons.codec.binary.Base64;

import org.apache.commons.lang3.StringUtils;

import sun.misc.BASE64Decoder;

import javax.crypto.Cipher;

import javax.crypto.KeyGenerator;

import javax.crypto.spec.SecretKeySpec;

import java.math.BigInteger;

public class AESCoder {

    //密钥 (秘钥为蓝喜分发的appSecret)

    private static final String KEY = "9035510808840034";

    //算法

    private static final String ALGORITHMSTR = "AES/ECB/PKCS5Padding";

   aes解密

    public static String aesDecrypt(String encrypt) {
        try {
            return aesDecrypt(encrypt, KEY);
        } catch (Exception e) {
            e.printStackTrace();
            return "";
        }
    }

    aes加密

    public static String aesEncrypt(String content) {
        try {
            return aesEncrypt(content, KEY);
        } catch (Exception e) {
            e.printStackTrace();
            return "";
        }
    }

  
将byte[]转为各种进制的字符串

    public static String binary(byte[] bytes, int radix){
        return new BigInteger(1, bytes).toString(radix);// 这里的1代表正数
    }

   base 64 encode

    public static String base64Encode(byte[] bytes){
        return Base64.encodeBase64String(bytes);
    }

  base 64 decode

    public static byte[] base64Decode(String base64Code) throws Exception {
        return StringUtils.isEmpty(base64Code) ? null : new BASE64Decoder().decodeBuffer(base64Code);
    }


 AES加密

    public static byte[] aesEncryptToBytes(String content, String encryptKey) throws Exception {
        KeyGenerator kgen = KeyGenerator.getInstance("AES");
        kgen.init(128);
        Cipher cipher = Cipher.getInstance(ALGORITHMSTR);
        cipher.init(Cipher.ENCRYPT_MODE, new SecretKeySpec(encryptKey.getBytes(), "AES"));

        return cipher.doFinal(content.getBytes("utf-8"));
    }


  AES加密为base 64 code

    public static String aesEncrypt(String content, String encryptKey) throws Exception {
        return base64Encode(aesEncryptToBytes(content, encryptKey));
    }

   AES解密

    public static String aesDecryptByBytes(byte[] encryptBytes, String decryptKey) throws Exception {
        KeyGenerator kgen = KeyGenerator.getInstance("AES");
        kgen.init(128);

        Cipher cipher = Cipher.getInstance(ALGORITHMSTR);
        cipher.init(Cipher.DECRYPT_MODE, new SecretKeySpec(decryptKey.getBytes(), "AES"));
        byte[] decryptBytes = cipher.doFinal(encryptBytes);
        return new String(decryptBytes, "UTF-8");
    }

    将base 64 code AES解密
   
    public static String aesDecrypt(String encryptStr, String decryptKey) throws Exception {
        return StringUtils.isEmpty(encryptStr) ? null : aesDecryptByBytes(base64Decode(encryptStr), decryptKey);
    }

    测试

    public static void main(String[] args) throws Exception {
        String content = "测试加密";
        System.out.println("加密前：" + content);
        System.out.println("加密密钥和解密密钥：" + KEY);
        String encrypt = aesEncrypt(content, KEY);
        System.out.println("加密后：" + encrypt);
        String decrypt = aesDecrypt(encrypt, KEY);
        System.out.println("解密后：" + decrypt);
    }
}
