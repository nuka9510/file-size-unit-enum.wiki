# FileSizeUnit

## Constructor

| Constructor |  |  |  |  |
| --- | --- | --- | --- | --- |
| FileSizeUnit |  |  |  | * `FileSizeUnit` 생성 |
|  | value | `string` | `require` | * `FileSizeUnit`객체 고유 값 |
|  | unitName | `string` | `require` | * 단위 명 |
|  | unitShortName | `string` | `require` | * 단위 축약명 |
|  | power | `number` | `require` | * 단위 별 승수 |

---

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| value | `string` | `readonly` | * `FileSizeUnit`객체 고유 값 |
| baseBytes | `number` \| `null` | `readonly` | * 기준 값 (단위 `bytes`) |
| power | `number` | `readonly` | * 단위 별 승수 |
| unitName | `string` | `readonly` | * 단위 명 |
| unitShortName | `string` | `readonly` | * 단위 축약명 |

---

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| transFromBytes |  | `fileSize` \| `null` |  | * `bytes`를 `unit`단위에 맞춰 변환한 객체 반환 <br><br> * 소수점 자릿수에 맞춰 버림 처리한다. |
|  | bytes | `number` | `require` | * 변환할 `bytes`값 |
|  | exp | `number` | `optional` | * 소숫점 자릿수 <br><br> * #default: `2` |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| valueOf |  | `FileSizeUnit` |  | * `value`를 고유 값으로 가지는 `FileSizeUnit`객체를 반환한다. |
|  | value | `string` | `require` | * `FileSizeUnit`객체 고유 값 |
| values |  | `Generator<FileSizeUnit, void, unknown>` |  | * `FileSizeUnit`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |

---

# IEC

* 정보 단위 (이진 접두어)

## Enum constants

| Constant |  |  |
| --- | --- | --- |
| B | `IEC` | * 바이트 |
| KB | `IEC` | * 키비바이트 |
| MB | `IEC` | * 메비바이트 |
| GB | `IEC` | * 기비바이트 |
| TB | `IEC` | * 테비바이트 |
| PB | `IEC` | * 페비바이트 |
| EB | `IEC` | * 엑스비바이트 |
| ZB | `IEC` | * 제비바이트 |
| YB | `IEC` | * 요비바이트 |

---

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| value | `string` | `readonly` | * `IEC`객체 고유 값 |
| baseBytes | `number` \| `null` | `readonly` | * 기준 값 (단위 `bytes`) |
| power | `number` | `readonly` | * 단위 별 승수 |
| unitName | `string` | `readonly` | * 단위 명 |
| unitShortName | `string` | `readonly` | * 단위 축약명 |

---

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| transFromBytes |  | `fileSize` \| `null` |  | * `bytes`를 `unit`단위에 맞춰 변환한 객체 반환 <br><br> * 소수점 자릿수에 맞춰 버림 처리한다. |
|  | bytes | `number` | `require` | * 변환할 `bytes`값 |
|  | exp | `number` | `optional` | * 소숫점 자릿수 <br><br> * #default: `2` |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| getDisplayUnit |  | `IEC` |  | * `bytes`에 최적화 된 `unit`을 반환한다. |
|  | bytes | `number` | `require` | * `bytes`값 |
| valueOf |  | `IEC` |  | * `value`를 고유 값으로 가지는 `IEC`객체를 반환한다. |
|  | value | `string` | `require` | * `IEC`객체 고유 값 |
| values |  | `Generator<IEC, void, unknown>` |  | * `IEC`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |

---

# SI

* 정보 단위 (십진 접두어)

## Enum constants

| Constant |  |  |
| --- | --- | --- |
| B | `SI` | * 바이트 |
| KB | `SI` | * 킬로바이트 |
| MB | `SI` | * 메가바이트 |
| GB | `SI` | * 기가바이트 |
| TB | `SI` | * 테라바이트 |
| PB | `SI` | * 페타바이트 |
| EB | `SI` | * 엑사바이트 |
| ZB | `SI` | * 제타바이트 |
| YB | `SI` | * 요타바이트 |

---

## Instance properties

| Property |  |  |  |
| --- | --- | --- | --- |
| value | `string` | `readonly` | * `SI`객체 고유 값 |
| baseBytes | `number` \| `null` | `readonly` | * 기준 값 (단위 `bytes`) |
| power | `number` | `readonly` | * 단위 별 승수 |
| unitName | `string` | `readonly` | * 단위 명 |
| unitShortName | `string` | `readonly` | * 단위 축약명 |

---

## Instance methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| transFromBytes |  | `fileSize` \| `null` |  | * `bytes`를 `unit`단위에 맞춰 변환한 객체 반환 <br><br> * 소수점 자릿수에 맞춰 버림 처리한다. |
|  | bytes | `number` | `require` | * 변환할 `bytes`값 |
|  | exp | `number` | `optional` | * 소숫점 자릿수 <br><br> * #default: `2` |

---

## Static methods

| Method |  |  |  |  |
| --- | --- | --- | --- | --- |
| getDisplayUnit |  | `SI` |  | * `bytes`에 최적화 된 `unit`을 반환한다. |
|  | bytes | `number` | `require` | * `bytes`값 |
| valueOf |  | `SI` |  | * `value`를 고유 값으로 가지는 `SI`객체를 반환한다. |
|  | value | `string` | `require` | * `SI`객체 고유 값 |
| values |  | `Generator<SI, void, unknown>` |  | * `SI`객체에 정의된 `enum`들을 `Generator`객체로 반환한다. |