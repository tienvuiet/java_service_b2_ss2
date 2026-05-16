Phần 1:
| POST                                           | PUT                                    |
| ---------------------------------------------- | -------------------------------------- |
| Dùng để tạo mới tài nguyên                     | Dùng để cập nhật tài nguyên đã tồn tại |
| Có thể tạo nhiều dữ liệu mới nếu gửi nhiều lần | Gửi nhiều lần vẫn cho kết quả như nhau |
| Không idempotent                               | Idempotent                             |

2 Idempotent là gì?
Gửi cùng một request nhiều lần thì kết quả hệ thống vẫn giống nhau.

3
Nếu client gửi request cập nhật nhưng ID không tồn tại:

hệ thống không báo lỗi
lại tự tạo customer mới

=> dẫn đến:

dữ liệu trùng lặp
sai logic nghiệp vụ
người dùng bấm cập nhật nhiều lần có thể sinh nhiều bản ghi

Phan 2:
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicLong;

@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    private List<Customer> customers = new ArrayList<>();
    private AtomicLong nextId = new AtomicLong(1);

    static class Customer {
        private Long id;
        private String name;
        private String email;

        public Customer() {}

        public Customer(Long id, String name, String email) {
            this.id = id;
            this.name = name;
            this.email = email;
        }

        public Long getId() {
            return id;
        }

        public void setId(Long id) {
            this.id = id;
        }

        public String getName() {
            return name;
        }

        public void setName(String name) {
            this.name = name;
        }

        public String getEmail() {
            return email;
        }

        public void setEmail(String email) {
            this.email = email;
        }
    }

    // POST - Tạo mới customer
    @PostMapping
    public ResponseEntity<Customer> createCustomer(@RequestBody Customer customer) {

        customer.setId(nextId.getAndIncrement());

        customers.add(customer);

        return new ResponseEntity<>(customer, HttpStatus.CREATED);
    }

    // PUT - Cập nhật customer đã tồn tại
    @PutMapping("/{id}")
    public ResponseEntity<Customer> updateCustomer(
            @PathVariable Long id,
            @RequestBody Customer customer) {

        Optional<Customer> existingCustomer = customers.stream()
                .filter(c -> c.getId().equals(id))
                .findFirst();

        if (existingCustomer.isPresent()) {

            Customer c = existingCustomer.get();

            c.setName(customer.getName());
            c.setEmail(customer.getEmail());

            return new ResponseEntity<>(c, HttpStatus.OK);
        }

        // Không tìm thấy customer
        return new ResponseEntity<>(HttpStatus.NOT_FOUND);
    }

    @GetMapping("/{id}")
    public ResponseEntity<Customer> getCustomerById(@PathVariable Long id) {

        return customers.stream()
                .filter(c -> c.getId().equals(id))
                .findFirst()
                .map(c -> new ResponseEntity<>(c, HttpStatus.OK))
                .orElse(new ResponseEntity<>(HttpStatus.NOT_FOUND));
    }
}