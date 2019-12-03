* Cách tính điểm trong Lucene và Elasticsearch
* Cách tăng điểm với câu query hoặc field
* Hiểu về term frequency, inverse document frequency và các hệ số liên quan khác
* Giảm tác động, tăng hiệu suất của việc tính điểm
* Sử dụng function_score để tính giá trị phức tạp 
* Bộ đệm field data và cách nó ảnh hưởng đến Elasticsearch 

Việc so khớp tài liệu với câu truy vấn là tính năng mà nhiều công cụ tìm kiếm và lưu trữ đã giới thiệu. 
Điều gì thực sự khác biệt giữa Elasticsearch và câu truy vấn thônng thường SELECT * FROM user WHERE name LIKE 'bo%'
đó là cách tính điểm độ liên quan của một tài liệu.

Khi bạn nhấp vào nút tìm kiếm thì điều mong đợi không chỉ là các giá trị khớp với câu truy vấn mà còn các giá trị được sắp xếp theo mức độ liên quan với các tiêu chí tìm kiếm. Elasticsearch thích hợp với điều này, có nhiều cách để tìm kiếm và xác định mức độ liên quan.

Chương này đề cập đến một cách linh hoạt về viêc chọn lọc dữ liệu và bộ đệm field data, nơi mà Elasticsearch lưu trữ giá trị của field các document đã được đánh index khi sắp xếp, scripting hoặc thống kê.

# 6.1 How scoring works in Elasticsearch

Tính điểm trong Lucene là một công thức sử dụng tài liệu được đề cập cùng một vài thông số để tính toán. 
Để bắt đầu tính điểm, Elasticsearch bắt đầu sử dụng tần suất của term được tìm kiếm cũng như mức độ phổ biến của term này.
Một term xuất hiện càng nhiều lần trong một document thì nó càng phù hợp, nhưng term xuất hiện ở càng nhiều document thì nó sẽ càng ít liên quan. Đây còn được gọi là TF-IDF (TF: term frequency - tần số thuật ngữ, IDF: inverse document frequency - tần số tài liệu nghịch đảo).

# 6.1.2 Term frequency

Cách đầu tiên để tính điểm của một docuemnt là tính toán tần suất của term trong document đó:

* 1: “We will discuss Elasticsearch at the next Big Data group.”
* 2: “Tuesday the Elasticsearch team will gather to answer questions about Elasticsearch.”

Chúng ta có thể thấy câu đầu tiên có 1 term Elasticsearch, còn câu 2 có 2 terms. Vì thế câu 2 sẽ có điểm cao hơn.

# 6.1.3 Inverse document frequency

Nghe có vẻ khá lạ nhưng term sẽ ít quan trọng hơn khi nó xuất hiện nhiều hơn ở tất cả các documents

* 1: “We use Elasticsearch to power the search for our website.” 
* 2: “The developers like Elasticsearch so far.”
* 3: “The scoring of documents is calculated by the scoring formula.”

Với term "Elasticsearch", nó đã xuất hiện trong 2 document nên tần suất tài liệu DF = 2
Còn term "The" xuất hiện trong cả 3 document và mặc dù ở doc3 xuất hiện tới 2 lần nhưng tần suất tài liệu DF = 3.

Tần số tài liệu nghịch đảo IDF giúp cân bằng lại tần suất term, tránh việc các term phổ biến dùng làm trở từ, bổ nghĩa xuất hiện quá nhiều, làm việc tính điểm không thực sự chính xác.

# 6.1.4 Lucene’s scoring formula

Công thức tính điểm mặc định của Lucene được biết đến là TF-IDF:

![](https://ayende.com/blog/Images/Windows-Live-Writer/Peeking-into-Lucene-The-term-doc-frequen_10A3E/image_thumb.png)

- tf = sqrt(term-freq) 
tần suất term xuất hiện trong document

- idf = log(numDocs/(docFreq+1)) + 1
term phổ biến sẽ ít quan trọng hơn term không phổ biến

- coord = overlap / maxOverlap
trong các terms nằm trong câu truy vấn, document nào chứa nhiều term hơn thì điểm cao hơn

- lengthNorm = 1/sqrt(numTerms)
term phù hợp nằm trong fiel mà có ít term thì điểm term đó sẽ cao hơn

- queryNorm = 1/sqrt(sumOfSquaredWeights) 
hệ số chuẩn hoá để tính điểm, không liên quan đến việc tính độ liên quan của document

Chúng ta có thể phát biểu công thức như sau: Điểm của câu truy vấn q và tài liệu d (cho các thuật ngữ t trong câu truy vấn) của căn bậc hai tần số của term trong tài liệu d, nhân tần số tài liệu nghịch đảo của term bình phương, nhân với hệ số chuẩn hóa cho trường trong tài liệu, nhân với mức tăng cho term.

 Hai điều còn thiếu: yếu tố phối hợp và chuẩn hóa truy vấn. Yếu tố phối hợp có tính đến số lượng tài liệu đã được tìm kiếm và bao nhiêu thuật ngữ được tìm thấy.

# 6.2 Other scoring methods

# 6.3 Boosting

Boosting là quá trình bạn có thể thay đổi mức độ liên quan của một tài liệu. Bạn có thể boosting trong lúc đánh indexing hoặc lúc truy vấn query.
Vì việc boosting các tài liệu trong lúc lưu trữ dữ liệu index và cách duy nhất để tính toán lại là re-index và công việc khá tốn kém hiệu năng nên nếu không cần thiết thì chúng ta nên boosting lúc truy vấn để sử dụng linh hoạt hơn.

# 6.3.1 Boosting at index time

Mặc dù chúng tôi không khuyến khích boostinng trong lúc đánh index, nhưng đôi khi nó cũng có ích ở một số trường hợp.
Chỉ cần khai báo boost với file muốn tăng điểm trong mapping.

curl -XPUT 'localhost:9200/get-together' -d' {
"mappings": {
  "group": {
    "properties": {
      "name": {
        "boost": 2.0,
        "type": "string"
      },
     }
    }
   }
  }

Sau khi mapping, bất kì document được đánh index nó sẽ tự động tính score với boost.
Một lý do khác để không boosting trong lúc indexing là khi đặt boost vào 1 field và muốn đặt boost cho những field khác, thì trọng số boost sẽ tăng lên theo cấp số nhân.

# 6.3.2 Boosting at query time

Hầu hết các câu truy vấn trong Elasticsearch đều hỗ trợ boosting. Có nhiều cách linh hoạt để tính điểm với function_score. Chỉ cần thêm tham số boost trong câu query:

"match": {
  "description": {
    "query": "elasticsearch big data",
    "boost": 2.5
  }
}

# 6.3.3 Queries spanning multiple fields

"multi_match": {
  "query": "elasticsearch big data",
  "fields": ["name^3", "description"],
  "boost": 2.5
}

# 6.4 Understanding how a document was scored with explain

Bạn có thể set explain: true để xem chi tiết cách tính điểm.

"query": {
  "match": {
   "description": "elasticsearch"
  }
},
"explain": true

