\# Xây dựng Module AI Product Recommendation



\## 1. Phân tích \& Thiết kế nghiệp vụ



\### Mô tả nghiệp vụ



Khi người dùng đang xem một sản phẩm, hệ thống sẽ tự động đề xuất các sản phẩm liên quan dựa trên lịch sử mua hàng và đặc điểm của sản phẩm hiện tại.



\### Input



\* userId

\* productId (sản phẩm đang xem)

\* Purchase History

\* Product Category



\### Output



\* Danh sách Top 10 sản phẩm đề xuất

\* Điểm liên quan (Relevance Score)

\* Trạng thái còn hàng của sản phẩm



\### Luồng xử lý



```text

User xem Product A

&#x20;       |

&#x20;       v

Lấy thông tin Product A

&#x20;       |

&#x20;       v

Lấy lịch sử mua hàng của User

&#x20;       |

&#x20;       v

Tìm các sản phẩm liên quan

(cùng category hoặc tương tự)

&#x20;       |

&#x20;       v

Loại bỏ sản phẩm hết hàng

&#x20;       |

&#x20;       v

Sắp xếp theo độ liên quan

&#x20;       |

&#x20;       v

Trả về Top 10 sản phẩm đề xuất

```



\---



\## 2. Workflow Prompt cho Antigravity



\### Prompt 1 - Phân tích nghiệp vụ



```text

Role:

Act as a Senior System Analyst.



Objective:

Phân tích yêu cầu thô của khách hàng và xây dựng Use Case cho module AI Product Recommendation.



Context:

Shop AI là hệ thống thương mại điện tử.



Khách hàng yêu cầu:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."



Constraints:

\- Không viết code.

\- Tự xác định actor.

\- Xác định Input/Output.

\- Xác định các trường hợp ngoại lệ.



Output Format:

1\. Actors

2\. Preconditions

3\. Main Flow

4\. Postconditions

5\. Exception Flow

```



\### Prompt 2 - Sinh Functional Requirements



```text

Role:

Act as a Business Analyst.



Task:

Xây dựng Functional Requirements cho module AI Product Recommendation.



Constraints:

\- Trả về tối đa 10 sản phẩm.

\- Không đề xuất sản phẩm hết hàng.

\- Nếu người dùng chưa từng mua hàng thì sử dụng Best Seller.

\- Nếu không tìm thấy sản phẩm liên quan thì trả về Popular Products.



Output Format:

FR-001, FR-002,...

Business Rules

Exception Flows

```



\### Prompt 3 - Sinh Data Dictionary



```text

Role:

Act as a Data Analyst.



Task:

Thiết kế Data Dictionary sơ bộ.



Output Format:



| Entity | Attribute | Data Type | Description |

```



\---



\## 3. Minh chứng thực tế (Text Log)



\### User



```text

Act as a Senior System Analyst.



Khách hàng yêu cầu:



"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."



Hãy phân tích nghiệp vụ và xây dựng Use Case.

```



\### AI



```text

Actors:

\- Customer



Preconditions:

\- Người dùng đã đăng nhập.

\- Sản phẩm đang xem tồn tại.



Main Flow:

1\. Người dùng truy cập trang chi tiết sản phẩm.

2\. Hệ thống lấy lịch sử mua hàng của người dùng.

3\. Hệ thống tìm các sản phẩm liên quan.

4\. Hệ thống loại bỏ các sản phẩm hết hàng.

5\. Hệ thống tính điểm liên quan.

6\. Hệ thống trả về Top 10 sản phẩm đề xuất.



Postconditions:

\- Danh sách gợi ý được hiển thị.



Exception Flow:

\- Người dùng chưa có lịch sử mua hàng.

\- Sản phẩm không tồn tại.

\- Không tìm thấy sản phẩm liên quan.

```



\### User



```text

Hãy xây dựng Functional Requirements theo chuẩn SRS.

```



\### AI



```text

FR-001

Hệ thống phải lấy lịch sử mua hàng của người dùng.



FR-002

Hệ thống phải phân tích sản phẩm liên quan dựa trên category.



FR-003

Hệ thống không được đề xuất sản phẩm hết hàng.



FR-004

Hệ thống chỉ trả về tối đa 10 sản phẩm.



FR-005

Nếu người dùng chưa có lịch sử mua hàng, hệ thống phải sử dụng danh sách Best Seller.



FR-006

Nếu không tìm thấy sản phẩm liên quan, hệ thống phải trả về Popular Products.



Business Rules



BR-001

Danh sách gợi ý phải được sắp xếp theo độ liên quan giảm dần.



BR-002

Một sản phẩm không được xuất hiện nhiều lần trong kết quả.



BR-003

Chỉ đề xuất các sản phẩm còn hàng.

```



\### User



```text

Thiết kế Data Dictionary sơ bộ.

```



\### AI



| Entity         | Attribute | Data Type | Description           |

| -------------- | --------- | --------- | --------------------- |

| User           | userId    | Long      | Mã người dùng         |

| Product        | productId | Long      | Mã sản phẩm           |

| Product        | category  | String    | Danh mục sản phẩm     |

| OrderHistory   | orderId   | Long      | Lịch sử mua hàng      |

| Recommendation | score     | Double    | Điểm liên quan        |

| Recommendation | productId | Long      | Sản phẩm được đề xuất |



\## Kết luận



Module AI Product Recommendation được xây dựng từ yêu cầu thô của khách hàng bằng workflow nhiều bước với Antigravity. Các prompt được sử dụng để chuyển đổi yêu cầu ban đầu thành Use Case Description, Functional Requirements và Data Dictionary theo chuẩn SRS.



