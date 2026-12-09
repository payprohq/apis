# PayPRO - Android ПОС холболт

[TOC]

## 1. Танилцуулга

Тус гарын авлага нь `Андройд` аппликейшнээс `PayPRO` төлбөрийн аппликэйшнтай холболт хийх талаар зааварчилгааг агуулсан болно.

## 1.1. Sequence Diagram

```seq
Client app->Payment app: Гүйлгээний хүсэлт\n
Note right of Payment app: Төлбөр төлөлт\nхийгдэнэ
Payment app->Client app: Гүйлгээний хариу
```

[==============]

## 1.2. Жишээ код

[Жишээ код (Java) - GitHub](https://github.com/payprohq/paypro-demo-java)
[Жишээ код (Kotlin) - GitHub](https://github.com/payprohq/paypro-demo)

[==============]

## 1.3. PayPRO SDK тохируулах

build.gradle файл дээр доорх байдлаар нэмж, sync хийх

```
implementation 'mn.lambda:paypro-sdk:1.0.73'
```

## 1.4. SDK функцуудтай ажиллах

PayProApi class нь SDK функцуудыг агуулсан байна.

### 1.4.1. SDK функцыг дуудаж ашиглах

```
class PayProApi {
    ...
    fun doSomething( // функцын нэр
        context: Context,
        callback: (PayProResponse<T>) -> Unit // хариу хүлээж авах callback
    )
    ...
}
```

### 1.4.2. Хүсэлтийн хариуг хүлээж авах

Callback функцын үрд дүнд ирж байгаа хариуг Амжилттай болон Амжилтгүй биелсэн эсэхийг дараах байдлаар шалгаж боловсруулна

```
api.doSomething(context) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
            println(it.data)
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

## 1.5. Гүйлгээ хийх

Гүйлгээ хийх функц.

```
class PayProApi {
    ...
    fun payment(
        context: Context,
        amount: Double, // Гүйлгээний дүн
        options: PaymentOptions,
        callback: (PayProResponse<PaymentResult>) -> Unit // Гүйлгээний хариу хүлээж авах callback
    )
    ...
}
```

[==============]

### 1.5.1. Гүйлгээ хийхэд шаардлагатай параметрүүд

| Параметр | Төрөл          | Тайлбар                     |
| -------- | -------------- | --------------------------- |
| amount   | double         | Гүйлгээ хийх дүн            |
| options  | PaymentOptions | Гүйлгээ хийх options утгууд |

`PaymentOptions` class нь дараах бүтэцтэй байна

```
class PaymentOptions(
    val payment: Int, // Төлбөрийн хэрэгслийн төрөл,
    val skipPrint: Boolean // Баримт хэвлэх эсэх
) {
    var terminalId: String? = null // Олон мерчанттай төхөөрөмж дээр гүйлгээ хийх терминалын дугаар
    var cardReadTimeout: Int? = null // Карт уншуулахыг хүлээх хугацаа, секундээр (10-600)
    var displayTitle: String? = null // Гүйлгээний дэлгэц дээр дүнгийн доор том, тодоор харуулах гарчиг
    var displayMessage: String? = null // Гарчгийн доор харуулах мессеж
}
```

Олон мерчанттай төхөөрөмж дээр аль терминал дээр гүйлгээ хийхийг `PaymentOptions.terminalId`
утгаар заана ([1.15](#h2-1-15-) хэсгийг үзнэ үү). SDK-ийн `1.0.71` хувилбараас
эхлэн ажиллана.

Карт уншуулахыг хүлээх хугацааг `PaymentOptions.cardReadTimeout` утгаар секундээр заана.
SDK-ийн `1.0.72` хувилбараас эхлэн ажиллана.

```
val options = PaymentOptions(payment, true)
options.cardReadTimeout = 45
api.payment(context, amount, options) { response -> }
```

- `10`-аас `600` хүртэлх утга авна. Дамжуулаагүй бол `30` секунд байна.
- `120`-оос их утга SDK-ийн `1.0.73` хувилбараас эхлэн ажиллана.
- Хүрээнээс гадуур утга дамжуулбал гүйлгээ эхлэхгүй, `PayProResponse.Error` хариу ирнэ.
- Утга дамжуулсан үед картыг уншиж чадаагүй бол (хугацаа дууссан эсвэл уншихад алдаа гарсан)
  PayPRO апп дахин оролдох эсэхийг асуухгүй, гүйлгээ шууд `PayProResponse.Error` хариутай дуусна.
- Утга дамжуулаагүй үед PayPRO апп дахин оролдох эсэхийг кассчнаас асууна. Кассчин татгалзвал эсвэл
  `10` секундын дотор хариулаагүй бол гүйлгээ `PayProResponse.Error` хариутай дуусна.
- ПИН код оруулах хугацаанд нөлөөлөхгүй.
- Энэ утгыг дэмждэггүй хуучин PayPRO апп утгыг тооцохгүй: `30` секунд хүлээгээд дахин оролдох эсэхийг
  кассчнаас хугацаагүй асууна.

Гүйлгээний дэлгэц дээр дүнгийн доор төлбөрийн зорилгыг харуулахдаа `PaymentOptions.displayTitle`
болон `PaymentOptions.displayMessage` утгыг ашиглана. SDK-ийн `1.0.73` хувилбараас эхлэн ажиллана.

```
val options = PaymentOptions(payment, true)
options.displayTitle = "Зогсоол А-12"
options.displayMessage = "3 цаг 44 мин"
api.payment(context, amount, options) { response -> }
```

- `displayTitle` нь том, тод гарчиг болж, `displayMessage` нь түүний доор энгийн хэмжээгээр гарна.
- Хоёуланг нь эсвэл аль нэгийг нь дамжуулж болно. Аль алийг нь дамжуулаагүй бол юу ч харагдахгүй.
- `displayMessage` доторх мөр шилжих тэмдэгт (`\n`) орсон газраас шинэ мөр эхэлнэ.
- `displayTitle` `2` мөрөнд, `displayMessage` `3` мөрөнд багтана. Дэлгэцийн өргөнөөс урт мөр өөрөө хугарч,
  хугарсан хэсэг нь мөрд тооцогдоно. Илүү гарсан хэсэг таслагдаж, төгсгөлд нь `…` гарна.
- Эдгээр утгыг дэмждэггүй хуучин PayPRO апп юу ч харуулахгүй, гүйлгээ хэвийн үргэлжилнэ.

### 1.5.2. Төлбөрийн хэрэгслийн утга

| Утга | Төрөл                        | Тайлбар                                                         |
| ---- | ---------------------------- | --------------------------------------------------------------- |
| 0    | Төлбөрийн хэрэгсэл сонгоогүй | Боломжит бүх төлбөрийн хэрэгслийн сонголтууд пос дээр гарч ирнэ |
| 1    | Карт                         | Зөвхөн картын гүйлгээ хийх үед                                  |
| 3    | SocialPay                    | Зөвхөн SocialPay - QR код ашиглан гүйлгээ хийх үед              |
| 4    | Monpay                       | Зөвхөн Monpay - QR код ашиглан гүйлгээ хийх үед                 |

[==============]

### 1.5.3. Гүйлгээний хариу - Амжилттай

Гүйлгээ амжилттай болсон үед `PayProResponse.Success` төрөлтэй хариу ирэх байх ба гүйлгээний мэдээллийг `data` талбараас авна.

```
api.payment(context, amount, options) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
            val data = it.data // PaymentResult төрөлтэй байна
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
        }
    }
}

```

`PaymentResult` class нь дараах бүтэцтэй байна

```
class PaymentResult(
    val merchantId: String, // Мерчант дугаар
    val terminalId: String, // Терминал дугаар
    val amount: Double, // Гүйлгээ хийсэн дүн
    val traceno: String, // Гүйлгээний trace дугаар
    val batchno: String, // Гүйлгээний batch дугаар
    val maskedPAN: String, // Картын маскалсан дугаар
    val systemRef: String, // System ref дугаар
    val approveCode: String, // Зөвшөөрлийн код
    val date: String, // Гүйлгээ хийгдсэн огноо
    val payment: Int, // Гүйлгээний төрөл
    val paymentLabel: String // Гүйлгээний төрөл текст утга
)
```

### 1.5.4. Гүйлгээний хариу - Амжилтгүй

Амжилтгүй болсон үед `PayProResponse.Error` төрөлтэй хариу ирнэ. Шалтгааныг `message` талбараас авна.

```
api.cardPayment(context, amount) {
    when(it) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

Эхлүүлсэн гүйлгээг хариу ирэхээс өмнө `cancel` функцээр цуцалж болно ([1.16](#h2-1-16-) хэсгийг үзнэ үү).
SDK-ийн `1.0.72` хувилбараас эхлэн ажиллана.

[==============]

## 1.6. Гүйлгээ буцаах

---

Олон мерчанттай төхөөрөмж дээр аль терминалын гүйлгээг буцаахыг `RefundOptions.terminalId`
утгаар заана ([1.15](#h2-1-15-) хэсгийг үзнэ үү). SDK-ийн `1.0.71` хувилбараас
эхлэн ажиллана.

[==============]

## 1.7. Өндөрлөгөө хийх

Өндөрлөгөө хийх функц. PayPRO апп өндөрлөгөө хийх гүйлгээ байгаа эсэхийг
шалгаад хэрэглэгчээс баталгаажуулалт авна.

```
class PayProApi {
    ...
    fun settlementStart(
        context: Context,
        callback: (PayProResponse<SettlementResult>) -> Unit // Өндөрлөгөөний хариу хүлээж авах callback
    )

    fun settlementStart(
        context: Context,
        options: SettlementOptions?,
        callback: (PayProResponse<SettlementResult>) -> Unit
    )
    ...
}
```

Олон мерчанттай төхөөрөмж дээр аль терминалын өндөрлөгөөг хийхийг `SettlementOptions.terminalId`
утгаар заана ([1.15](#h2-1-15-) хэсгийг үзнэ үү). SDK-ийн `1.0.71` хувилбараас
эхлэн ажиллана.

[==============]

### 1.7.1. Өндөрлөгөөний хариу - Амжилттай

Өндөрлөгөө амжилттай болсон үед `PayProResponse.Success` төрөлтэй хариу ирэх ба
өндөрлөгөөний мэдээллийг `data` талбараас авна.

```
api.settlementStart(context) { response ->
    when(response) {
        is PayProResponse.Success -> {
            // Амжилттай
            val data = response.data // SettlementResult төрөлтэй байна
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
        }
    }
}

```

`SettlementResult` class нь дараах бүтэцтэй байна

```
class SettlementResult(
    val merchantId: String, // Мерчант дугаар
    val terminalId: String, // Терминал дугаар
    val amount: Double, // Гүйлгээ хийсэн дүн
    val count: Int, // Гүйлгээний тоо
    val settlementAmount: Double?, // Дансанд орох дүн
    val date: String, // Гүйлгээ хийгдсэн огноо
    val no: Int, // Нэгтгэл дугаар
)
```

### 1.7.2. Өндөрлөгөөний хариу - Амжилтгүй эсвэл цуцлагдсан

Амжилтгүй эсвэл цуцлагдсан үед `PayProResponse.Error` төрөлтэй хариу ирнэ.
Шалтгааныг `message`, үр дүнгийн төрлийг `code` талбараас авна.

| `code`                               | Утга                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `PayProError.USER_CANCELLED` (`-2`)  | Өндөрлөгөө хийх гүйлгээ байгаа үед хэрэглэгч `Үгүй` товч дарсан эсвэл үйлдлийг цуцалсан.               |
| `PayProError.NO_TRANSACTIONS` (`-3`) | Өндөрлөгөө хийх гүйлгээ байхгүй. PayPRO апп `OK` товч харуулах ба товчийг дарахад энэ үр дүнг буцаана. |
| `PayProError.ERROR` (`-1`)           | Бусад ерөнхий алдаа.                                                                                   |

```
api.settlementStart(context) { response ->
    when(response) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            when(response.code) {
                PayProError.USER_CANCELLED -> {
                    // Гүйлгээ байсан боловч хэрэглэгч өндөрлөгөөг цуцалсан
                }
                PayProError.NO_TRANSACTIONS -> {
                    // Өндөрлөгөө хийх гүйлгээ байхгүй
                }
                else -> {
                    println("алдаа: ${response.message}")
                }
            }
        }
    }
}
```

[==============]

## 1.8. Гүйлгээний жагсаалт

Гүйлгээний жагсаалт харах функц.

```
class PayProApi {
    ...
    fun transactionList(
        context: Context,
        callback: (PayProResponse<Empty>) -> Unit
    )

    fun transactionList(
        context: Context,
        options: TransactionListOptions?,
        callback: (PayProResponse<Empty>) -> Unit
    )
    ...
}
```

Олон мерчанттай төхөөрөмж дээр аль терминалын жагсаалтыг нээхийг `TransactionListOptions.terminalId`
утгаар заана ([1.15](#h2-1-15-) хэсгийг үзнэ үү). SDK-ийн `1.0.71` хувилбараас
эхлэн ажиллана.

[==============]

## 1.9. Баримт хэвлэх

POS төхөөрөмж дээр баримт хэвлэх үед ашиглана. Баримт хэвлэх талаар дэлгэрэнгүй жишээг Демо кодноос харна уу.

```
class PayProApi {
    ...
    fun print(
        context: Context,
        payload: String, // Баримтын хэвлэх дата
        callback: (PayProResponse<Empty>) -> Unit // Хэвлэх үйлдлийн хариуг хүлээж авах callback
    )
    ...
}
```

### 1.9.1. Баримт хэвлэхэд шаардлагатай параметрүүд

| Параметр | Төрөл  | Тайлбар                                                                     |
| -------- | ------ | --------------------------------------------------------------------------- |
| payload  | string | Хэвлэх мэдээллийг `json` форматтайгаар дамжуулна, жишээ кодтой танилцана уу |

### 1.9.2. Баримт Амжилттай хэвлэгдэх

Баримт амжилттай хэвлэгдсэн үед `PayProResponse.Success` төрөлтэй хариу ирнэ.

```
api.print(context, payload) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
        }
        is PayProResponse.Error -> {
        }
    }
}
```

### 1.9.3. Баримт хэвлэлт амжилтгүй болох

Баримтын цаас дууссан эсвэл бусад тохиолдолд `PayProResponse.Error` төрөлтэй хариу ирнэ. Шалтгааныг `message` талбараас авна.

```
api.print(context, payload) {
    when(it) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

[==============]

## 1.10. Баримт хэвлэх (With PayPRO UI)

---

[==============]

## 1.11. ПОС Төхөөрөмжийн мэдээлэл авах

Пос төхөөрөмжийн мэдээлэл авах

```
class PayProApi {
    ...
    fun getDeviceInfo(
        context: Context,
        callback: (PayProResponse<DeviceInfo>) -> Unit // Төхөөрөмжийн мэдээлэл хүлээж авах callback
    )
    ...
}
```

[==============]

### 1.11.1. Төхөөрөмжийн мэдээлэл - Амжилттай

Төхөөрөмжийн мэдээлэл амжилттай авсан үед `PayProResponse.Success` төрөлтэй хариу ирэх байх ба төхөөрөмжийн мэдээллийг `data` талбараас авна.

```
api.getDeviceInfo(context) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
            val data = it.data // DeviceInfo төрөлтэй байна
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
        }
    }
}

```

`DeviceInfo` class нь дараа бүтэцтэй байна

```
class DeviceInfo(
    val serialNumber: String, // Төхөөрөмжийн Сериал дугаар
)
```

### 1.11.2. Төхөөрөмжийн мэдээлэл - Амжилтгүй

Амжилтгүй болсон үед `PayProResponse.Error` төрөлтэй хариу ирнэ. Шалтгааныг `message` талбараас авна.

```
api.getDeviceInfo(context) {
    when(it) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

## 1.12. NFC картын сериал дугаар авах

NFC картын сериал дугаар авах үед дараах функцыг дуудна

```
class PayProApi {
    ...
    fun readCardUID(
        context: Context,
        timeout: Int,
        callback: (PayProResponse<NFCCard>) -> Unit // NFC картын мэдээлэл хүлээж авах callback
    )
    ...
}
```

[==============]

### 1.12.1. NFC карт - Амжилттай

NFC карт амжилттай уншигдсан үед `PayProResponse.Success` төрөлтэй хариу ирэх байх ба картын мэдээллийг `data` талбараас авна.

```
api.readCardUID(context, timeout) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
            val data = it.data // NFCCard төрөлтэй байна
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
        }
    }
}

```

`NFCCard` class нь дараа бүтэцтэй байна

```
class NFCCard(
    val uid: String, // Картын UID
    val fullUid: String, // Картын бүтэн UID
)
```

`uid` нь картын үндсэн сериал дугаар, `fullUid` нь картын бүтэн UID утга байна. Зарим картын хувьд `fullUid` нь `uid`-тай ижил утгатай байж болно.

### 1.12.2. NFC карт - Амжилтгүй

Амжилтгүй болсон үед `PayProResponse.Error` төрөлтэй хариу ирнэ. Шалтгааныг `message` талбараас авна.

```
api.readCardUID(context) {
    when(it) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

[==============]

## 1.13. Туузан картын мэдээлэл авах

Туузан картын мэдээлэл авах үед дараах функцыг дуудна

```
class PayProApi {
    ...
    fun readMagCard(
        context: Context,
        timeout: Int,
        callback: (PayProResponse<MagCard>) -> Unit // NFC картын мэдээлэл хүлээж авах callback
    )
    ...
}
```

[==============]

### 1.13.1. Туузан карт - Амжилттай

Туузан карт амжилттай уншигдсан үед `PayProResponse.Success` төрөлтэй хариу ирэх байх ба картын мэдээллийг `data` талбараас авна.

```
api.readMagCard(context, timeout) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
            val data = it.data // MagCard төрөлтэй байна
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
        }
    }
}

```

`MagCard` class нь дараа бүтэцтэй байна

```
class MagCard(
    val track1: String, // track1
    val track2: String, // track2
    val track3: String, // track3
)
```

### 1.13.2. Туузан карт - Амжилтгүй

Амжилтгүй болсон үед `PayProResponse.Error` төрөлтэй хариу ирнэ. Шалтгааныг `message` талбараас авна.

```
api.readMagCard(context) {
    when(it) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

[==============]

## 1.14. Иргэний үнэмлэхийн мэдээлэл унших

Иргэний үнэмлэхийн мэдээлэл унших үед дараах функцыг дуудна

```
class PayProApi {
    ...
    fun readIDCard(
        context: Context,
        timeout: Int,
        callback: (PayProResponse<IDCard>) -> Unit // Иргэний үнэмлэхийн мэдээлэл хүлээж авах callback
    )
    ...
}
```

[==============]

### 1.14.1. Иргэний үнэмлэхийн мэдээлэл - Амжилттай

Иргэний үнэмлэхийн мэдээлэл амжилттай уншигдсан үед `PayProResponse.Success` төрөлтэй хариу ирэх байх ба Иргэний үнэмлэхийн мэдээллийг `data` талбараас авна.

```
api.readIDCard(context, timeout) {
    when(it) {
        is PayProResponse.Success -> {
            // Амжилттай
            val data = it.data // IDCard төрөлтэй байна
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
        }
    }
}

```

`IDCard` class нь дараа бүтэцтэй байна

```
class IDCard(
    var givenName: String? = null
    var registrationNumber: String? = null
    var dateOfBirth: String? = null
    var sex: String? = null
    var surname: String? = null
    var familyName: String? = null
    var dateOfExpiry: String? = null
    var dateOfIssue: String? = null
    var issuingAuthority: String? = null
    var birthPlace: String? = null
    var civilID: String? = null
    var idCardNum: String? = null
    var address: String? = null
)
```

### 1.14.2. Иргэний үнэмлэхийн мэдээлэл - Амжилтгүй

Амжилтгүй болсон үед `PayProResponse.Error` төрөлтэй хариу ирнэ. Шалтгааныг `message` талбараас авна.

```
api.readIDCard(context) {
    when(it) {
        is PayProResponse.Success -> {
        }
        is PayProResponse.Error -> {
            // Амжилтгүй
            println("алдаа: ${it.message}")
        }
    }
}
```

[==============]

## 1.15. Олон мерчанттай ПОС төхөөрөмж

Нэг ПОС төхөөрөмж дээр хэд хэдэн мерчант (терминал) бүртгэлтэй байж болно. Энэ үед
гүйлгээ, буцаалт, өндөрлөгөө, гүйлгээний жагсаалтыг аль терминал дээр хийхийг `terminalId` утгаар заана.
SDK-ийн `1.0.71` хувилбараас эхлэн дэмжинэ.

```
// Гүйлгээ хийх
val options = PaymentOptions(payment, true, referralcode)
options.terminalId = "12345678"
api.payment(context, amount, options) { response -> }

// Гүйлгээ буцаах
val refundOptions = RefundOptions(true, referralcode)
refundOptions.terminalId = "12345678"
api.refund(context, traceno, refundOptions) { response -> }

// Өндөрлөгөө хийх
val settlementOptions = SettlementOptions()
settlementOptions.terminalId = "12345678"
api.settlementStart(context, settlementOptions) { response -> }

// Гүйлгээний жагсаалт харах
val listOptions = TransactionListOptions()
listOptions.terminalId = "12345678"
api.transactionList(context, listOptions) { response -> }
```

[==============]

### 1.15.1. terminalId дамжуулах дүрэм

| Төхөөрөмж                 | `terminalId`           | Үр дүн                                         |
| ------------------------- | ---------------------- | ---------------------------------------------- |
| Нэг мерчанттай            | Дамжуулаагүй           | Хэвийн ажиллана                                |
| Нэг мерчанттай            | Дамжуулсан             | Төхөөрөмжийн терминалтай таарч байвал ажиллана |
| Олон мерчанттай           | Дамжуулаагүй           | Татгалзана: `PayProError.TERMINAL_ID_REQUIRED` |
| Олон мерчанттай           | Дамжуулсан             | Заасан терминал дээр ажиллана                  |
| Нэг болон Олон мерчанттай | Төхөөрөмжид бүртгэлгүй | Татгалзана: `PayProError.TERMINAL_ID_UNKNOWN`  |

- Гүйлгээний хариуд ирсэн `terminalId` утгыг хадгалж, тухайн гүйлгээг буцаахдаа мөн утгыг дамжуулна.
- `terminalId` заасан гүйлгээний өмнө тухайн терминал дээр өндөрлөгөө хийх шаардлагатай бол
  PayPRO апп өндөрлөгөөг автоматаар хийж, дараа нь гүйлгээг үргэлжлүүлнэ.
- Хүсэлтийн дараа PayPRO апп заасан терминал дээрээ идэвхтэй үлдэнэ.

### 1.15.2. terminalId-тай холбоотой алдааны код

Доорх тохиолдлуудад гүйлгээ эхлээгүй байна.

| `code`                                         | Утга                                                                                        |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `PayProError.TERMINAL_ID_REQUIRED` (`-5`)      | Олон мерчанттай төхөөрөмж рүү `terminalId` дамжуулаагүй.                                    |
| `PayProError.TERMINAL_ID_UNKNOWN` (`-6`)       | Дамжуулсан `terminalId` тухайн төхөөрөмжид бүртгэлгүй.                                      |
| `PayProError.TERMINAL_ID_NOT_SUPPORTED` (`-7`) | Суусан PayPRO апп `terminalId`, `merchantList` дэмждэггүй хуучин хувилбар. Аппыг шинэчилнэ. |

### 1.15.3. Мерчантын жагсаалт авах

Төхөөрөмж дээр бүртгэлтэй мерчантуудыг `merchantList` функцээр авна. Нэг мерчанттай төхөөрөмж
нэг элементтэй жагсаалт буцаана.

```
class PayProApi {
    ...
    fun merchantList(
        context: Context,
        callback: (PayProResponse<List<Merchant>>) -> Unit
    )
    ...
}
```

```
api.merchantList(context) { response ->
    when (response) {
        is PayProResponse.Success -> {
            response.data.forEach { merchant ->
                println("${merchant.terminalId}: ${merchant.name}")
            }
        }
        is PayProResponse.Error -> {
            println("${response.message}, ${response.code}")
        }
    }
}
```

| Талбар       | Төрөл  | Тайлбар                                             |
| ------------ | ------ | --------------------------------------------------- |
| `terminalId` | String | Терминалын дугаар. Хүсэлтэд дамжуулах `terminalId`. |
| `name`       | String | Мерчантын нэр.                                      |

PayPRO апп тохируулагдаагүй бол алдаа буцаана.

[==============]

## 1.16. Гүйлгээ цуцлах

`payment` функцээр эхлүүлээд хариу нь хараахан ирээгүй байгаа гүйлгээг `cancel` функцээр цуцална.
Кассчин ПОС дээр гүйлгээг цуцлахтай ижил үйлдэл бөгөөд PayPRO апп боломжтой үед л цуцална.
SDK-ийн `1.0.72` хувилбараас эхлэн дэмжинэ.

```
class PayProApi {
    ...
    fun cancel(
        context: Context,
        callback: (PayProResponse<Empty>) -> Unit // Цуцлах хүсэлтийн хариу хүлээж авах callback
    )
    ...
}
```

- `cancel` нь гүйлгээг заах параметргүй: тухайн аппын нээлттэй байгаа гүйлгээг цуцална.
- `cancel`-ийн callback нь PayPRO апп цуцлах хүсэлтийг хүлээн авсан эсэхийг л илтгэнэ.
  Гүйлгээний хариу урьдын адил `payment` функцэд дамжуулсан callback-аар ирнэ.
- Зөвхөн гүйлгээг цуцална. Буцаалт, өндөрлөгөө зэрэг бусад хүсэлтийг цуцлахгүй.

[==============]

### 1.16.1. Цуцлах хүсэлт илгээх

Гүйлгээний үед ПОС дээр PayPRO аппын дэлгэц харагдаж байх тул `cancel` функцийг кассын аппын
хүлээх хугацаа дуусах, серверээс цуцлах команд ирэх зэрэг үед дуудна.

```
api.payment(context, amount, options) { response ->
    // Цуцлагдсан гүйлгээний хариу энд PayProResponse.Error төрөлтэй ирнэ
}

// Гүйлгээ нээлттэй байх үед
api.cancel(context) { response ->
    when (response) {
        is PayProResponse.Success -> {
            // PayPRO апп цуцлах хүсэлтийг хүлээн авсан. Гүйлгээний хариуг payment callback-аас авна
        }
        is PayProResponse.Error -> {
            when (response.code) {
                PayProError.NOT_CANCELLABLE -> {
                    // Цуцлагдаагүй. Гүйлгээ үргэлжилж байгаа бол хариу нь payment callback-аар ирнэ
                }
                PayProError.CANCEL_NOT_SUPPORTED -> {
                    // PayPRO аппыг шинэчлэх шаардлагатай
                }
                else -> {
                    // Бусад алдаа
                }
            }
        }
    }
}
```

Цуцлагдсан гүйлгээний хариу нь кассчин ПОС дээр гүйлгээг цуцалсан үеийнхтэй ижил `PayProResponse.Error` байна.

### 1.16.2. Цуцлах боломжтой үе

| Гүйлгээний явц                                                  | `cancel`-ийн үр дүн                       |
| --------------------------------------------------------------- | ----------------------------------------- |
| Карт уншуулахыг хүлээж байгаа                                   | Цуцална                                   |
| QR төлбөр хүлээж байгаа, төлбөрийг лавлаж байгаа                | Цуцална                                   |
| Карт уншуулсан: картыг уншиж байгаа, ПИН код оруулж байгаа      | Татгалзана: `PayProError.NOT_CANCELLABLE` |
| Карт уншигдсан, гүйлгээ банк руу илгээгдсэн                     | Татгалзана: `PayProError.NOT_CANCELLABLE` |
| Бусад үе (төлбөрийн хэрэгсэл сонгох цэс, баримт хэвлэх гэх мэт) | Татгалзана: `PayProError.NOT_CANCELLABLE` |

- Хэрэглэгч картаа уншуулсан мөчөөс `cancel` татгалзагдаж, гүйлгээ үргэлжилнэ. Гүйлгээний хариу
  `payment` функцэд дамжуулсан callback-аар ирэхийг хүлээнэ.
- Карт уншилт амжилтгүй болж, PayPRO апп дахин оролдох эсэхийг асууж байгаа үед `cancel` дахин
  цуцална.
- QR төлбөрийг цуцлахад нэхэмжлэх хүчингүй болохгүй. Хэрэглэгч QR кодыг өмнө нь уншуулсан бол
  цуцалсны дараа төлбөр хийгдэж болзошгүй тул дахин төлбөр авахаасаа өмнө шалгана.

### 1.16.3. cancel-тэй холбоотой алдааны код

Доорх тохиолдлуудад юу ч цуцлагдаагүй байна.

| `code`                                    | Утга                                                                    |
| ----------------------------------------- | ----------------------------------------------------------------------- |
| `PayProError.NOT_CANCELLABLE` (`-8`)      | Цуцлах нээлттэй гүйлгээ байхгүй, эсвэл гүйлгээг цуцлах боломжгүй үе.    |
| `PayProError.CANCEL_NOT_SUPPORTED` (`-9`) | Суусан PayPRO апп `cancel` дэмждэггүй хуучин хувилбар. Аппыг шинэчилнэ. |
| `PayProError.ERROR` (`-1`)                | Бусад ерөнхий алдаа.                                                    |

[==============]
