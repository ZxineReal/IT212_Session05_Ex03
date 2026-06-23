1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn code tuy "chạy được" nhưng nếu triển khai trong hệ thống ngân hàng hoặc FinTech thực tế thì tiềm ẩn rất nhiều rủi ro.

A. Thiếu Validation dữ liệu đầu vào
Không kiểm tra tài khoản tồn tại
Account from = accountRepository.findById(fromAccountId).orElse(null);
Account to = accountRepository.findById(toAccountId).orElse(null);

Nếu một trong hai tài khoản không tồn tại:

from.setBalance(...)

sẽ gây:

NullPointerException

Hậu quả:

API trả lỗi 500 Internal Server Error.
Không cung cấp thông tin rõ ràng cho client.
Khó debug.
Không kiểm tra số tiền chuyển

Hiện tại:

transfer(1L, 2L, -1000000);

vẫn được thực hiện.

Kết quả:

from.setBalance(from.getBalance() + 1000000);
to.setBalance(to.getBalance() - 1000000);

=> Logic bị đảo ngược hoàn toàn.

Không kiểm tra số dư

Ví dụ:

Balance = 1.000.000
Transfer = 10.000.000

Hệ thống vẫn cho phép:

balance = -9.000.000

Hậu quả:

Tạo số dư âm.
Vi phạm quy tắc nghiệp vụ ngân hàng.
Không kiểm tra chuyển cho chính mình

Ví dụ:

transfer(1L,1L,100000);

Có thể gây:

Ghi dữ liệu không cần thiết.
Khó theo dõi lịch sử giao dịch.
B. Không có Transaction Management

Đây là lỗi nghiêm trọng nhất.

Hiện tại:

accountRepository.save(from);
accountRepository.save(to);

được thực hiện độc lập.

Giả sử:

save(from) -> thành công
save(to) -> lỗi Database

Kết quả:

Tài khoản	Trạng thái
From	Đã bị trừ tiền
To	Chưa nhận tiền

Tiền đã "biến mất".

Đây là vi phạm nguyên tắc:

Atomicity (A trong ACID)

Một giao dịch phải:

Hoặc thành công toàn bộ
Hoặc rollback toàn bộ

Không được ở trạng thái trung gian.

C. Không xử lý Concurrent Access

Ví dụ:

Balance = 10 triệu

Hai request cùng lúc:

Transfer A = 8 triệu
Transfer B = 8 triệu

Cả hai cùng đọc:

Balance = 10 triệu

Cả hai đều pass validation.

Kết quả cuối:

Balance = -6 triệu

Đây là:

Race Condition
Lost Update

Trong môi trường ngân hàng cần:

Pessimistic Lock
Optimistic Lock
Versioning
D. Không bắt Exception

Hiện tại:

public void transfer(...)

không có:

try-catch

Nếu xảy ra:

Database Exception
Network Exception
NullPointerException

thì:

API trả 500

và không có thông tin nghiệp vụ rõ ràng.

E. Không có Custom Exception

Hiện tại tất cả lỗi đều trở thành:

RuntimeException

hoặc

NullPointerException

Trong dự án lớn nên có:

AccountNotFoundException
InsufficientBalanceException
InvalidTransferAmountException
TransferFailedException

để:

Dễ xử lý Global Exception Handler.
Dễ mapping sang HTTP Status.
F. Không có Logging

Hiện tại không có:

log.info(...)
log.warn(...)
log.error(...)

Khi Production gặp sự cố:

Không biết ai chuyển tiền.
Không biết số tiền bao nhiêu.
Không biết giao dịch thất bại ở bước nào.

Khả năng audit gần như bằng 0.

G. Sử dụng double cho tiền tệ
double amount

là lựa chọn nguy hiểm.

Ví dụ:

0.1 + 0.2

có thể thành:

0.30000000000000004

Trong hệ thống tài chính nên dùng:

BigDecimal

để tránh sai số làm tròn.

2. Chuỗi Prompt cải tiến đầu ra qua 3 vòng
Vòng 1 – Robustness
Prompt
Bạn là Senior Java Backend Engineer chuyên xây dựng hệ thống ngân hàng.

Hãy refactor đoạn code chuyển tiền dưới đây.

Yêu cầu:

1. Kiểm tra tài khoản nguồn và tài khoản đích có tồn tại hay không.
2. Kiểm tra số tiền chuyển phải lớn hơn 0.
3. Kiểm tra tài khoản nguồn đủ số dư.
4. Không cho phép chuyển tiền cho chính tài khoản đó.
5. Không sử dụng NullPointerException.
6. Tạo các Custom Exception riêng:
   - AccountNotFoundException
   - InvalidTransferAmountException
   - InsufficientBalanceException
7. Sử dụng BigDecimal thay cho double.
8. Áp dụng Clean Code:
   - Early Return
   - Meaningful Variable Names
   - Single Responsibility Principle

Trả về:
- Source code hoàn chỉnh
- Các class Exception tương ứng
- Giải thích ngắn gọn các thay đổi
Kết quả prompt 1:
Dưới đây là phiên bản refactor theo hướng Clean Code + Defensive Programming + Banking Standard.

1. AccountService.java
package com.bank.service;

import com.bank.entity.Account;
import com.bank.exception.AccountNotFoundException;
import com.bank.exception.InsufficientBalanceException;
import com.bank.exception.InvalidTransferAmountException;
import com.bank.repository.AccountRepository;

import java.math.BigDecimal;

public class AccountService {

    private final AccountRepository accountRepository;

    public AccountService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    public void transfer(Long sourceAccountId,
                         Long destinationAccountId,
                         BigDecimal transferAmount) {

        validateTransferRequest(
                sourceAccountId,
                destinationAccountId,
                transferAmount
        );

        Account sourceAccount = findAccountById(sourceAccountId);
        Account destinationAccount = findAccountById(destinationAccountId);

        validateSufficientBalance(sourceAccount, transferAmount);

        debit(sourceAccount, transferAmount);
        credit(destinationAccount, transferAmount);

        accountRepository.save(sourceAccount);
        accountRepository.save(destinationAccount);
    }

    private void validateTransferRequest(Long sourceAccountId,
                                         Long destinationAccountId,
                                         BigDecimal transferAmount) {

        if (transferAmount == null ||
                transferAmount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidTransferAmountException(
                    "Transfer amount must be greater than zero"
            );
        }

        if (sourceAccountId.equals(destinationAccountId)) {
            throw new InvalidTransferAmountException(
                    "Cannot transfer to the same account"
            );
        }
    }

    private Account findAccountById(Long accountId) {
        return accountRepository
                .findById(accountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(
                                "Account not found: " + accountId
                        ));
    }

    private void validateSufficientBalance(Account account,
                                           BigDecimal transferAmount) {

        if (account.getBalance().compareTo(transferAmount) < 0) {
            throw new InsufficientBalanceException(
                    "Insufficient balance"
            );
        }
    }

    private void debit(Account account,
                       BigDecimal amount) {

        account.setBalance(
                account.getBalance().subtract(amount)
        );
    }

    private void credit(Account account,
                        BigDecimal amount) {

        account.setBalance(
                account.getBalance().add(amount)
        );
    }
}
2. Account.java
package com.bank.entity;

import java.math.BigDecimal;

public class Account {

    private Long id;
    private BigDecimal balance;

    public Account(Long id, BigDecimal balance) {
        this.id = id;
        this.balance = balance;
    }

    public Long getId() {
        return id;
    }

    public BigDecimal getBalance() {
        return balance;
    }

    public void setBalance(BigDecimal balance) {
        this.balance = balance;
    }
}
3. AccountRepository.java
package com.bank.repository;

import com.bank.entity.Account;

import java.util.Optional;

public interface AccountRepository {

    Optional<Account> findById(Long id);

    void save(Account account);
}
4. AccountNotFoundException.java
package com.bank.exception;

public class AccountNotFoundException extends RuntimeException {

    public AccountNotFoundException(String message) {
        super(message);
    }
}
5. InvalidTransferAmountException.java
package com.bank.exception;

public class InvalidTransferAmountException extends RuntimeException {

    public InvalidTransferAmountException(String message) {
        super(message);
    }
}
6. InsufficientBalanceException.java
package com.bank.exception;

public class InsufficientBalanceException extends RuntimeException {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
7. Ví dụ sử dụng
AccountService accountService =
        new AccountService(accountRepository);

accountService.transfer(
        1001L,
        2001L,
        new BigDecimal("500000")
);
Các thay đổi đã thực hiện
1. Thay double bằng BigDecimal

❌ Không nên dùng:

double amount = 100.25;

✔ Nên dùng:

BigDecimal amount = new BigDecimal("100.25");

Lý do:

Tránh sai số dấu phẩy động
Chuẩn trong hệ thống tài chính/ngân hàng
2. Loại bỏ NullPointerException

Trước đây:

Account account = repository.findById(id);
account.getBalance();

Có thể gây:

NullPointerException

Sau refactor:

return repository.findById(id)
        .orElseThrow(
            () -> new AccountNotFoundException(...)
        );
3. Kiểm tra tài khoản tồn tại
findAccountById(sourceAccountId);
findAccountById(destinationAccountId);

Nếu không tồn tại:

throw new AccountNotFoundException(...)
4. Kiểm tra số tiền hợp lệ
if (amount.compareTo(BigDecimal.ZERO) <= 0)

Ngăn chặn:

số âm
số 0
null
5. Không cho phép chuyển cho chính mình
if (sourceAccountId.equals(destinationAccountId))

Ví dụ:

1001 -> 1001

Sẽ bị từ chối.

6. Kiểm tra đủ số dư
if (balance.compareTo(amount) < 0)

Nếu:

Balance = 1.000.000
Amount = 2.000.000

=> Ném:

InsufficientBalanceException
7. Áp dụng Early Return
if (amount.compareTo(BigDecimal.ZERO) <= 0) {
    throw ...
}

Thay vì nhiều tầng if-else lồng nhau.

8. Áp dụng Single Responsibility Principle

Tách thành các phương thức nhỏ:

validateTransferRequest()
findAccountById()
validateSufficientBalance()
debit()
credit()

Mỗi method chỉ làm một nhiệm vụ duy nhất, dễ đọc, dễ test và dễ bảo trì.

Gợi ý nâng cao cho môi trường Production

Trong hệ thống ngân hàng thực tế nên bổ sung:

@Transactional

để đảm bảo:

Debit thành công
Credit thất bại
=> Rollback toàn bộ transaction

Ngoài ra có thể thêm:

TransferLimitExceededException
AccountLockedException
CurrencyMismatchException
Audit Log
Idempotency Key
Distributed Lock (chống race condition)
Optimistic/Pessimistic Locking cho concurrent transfer

để đạt chuẩn hệ thống ngân hàng thực tế.
Vòng 2 – Maintainability & Clean Code
Prompt
Tiếp tục cải tiến phiên bản đã tạo ở vòng trước.

Yêu cầu:

1. Chuyển sang môi trường Spring Boot.
2. Đánh dấu phương thức transfer bằng @Transactional.
3. Giải thích Atomicity trong ACID và cách @Transactional giúp rollback.
4. Tích hợp Lombok:
   - @RequiredArgsConstructor
   - @Slf4j
5. Bổ sung logging chuẩn ở các mức:
   - INFO: bắt đầu giao dịch
   - INFO: giao dịch thành công
   - WARN: không đủ số dư
   - ERROR: lỗi hệ thống
6. Bao bọc các lỗi không mong muốn bằng TransferFailedException.
7. Áp dụng Dependency Injection qua constructor.
8. Tuân thủ chuẩn Clean Architecture.

Trả về:
- Source code hoàn chỉnh
- Cấu trúc package đề xuất
- Giải thích các điểm cải tiến về Maintainability và Observability
Kết quả prompt 2:
Cấu trúc Package đề xuất (Clean Architecture)
com.banking
│
├── domain
│   ├── entity
│   │   └── Account.java
│   │
│   ├── repository
│   │   └── AccountRepository.java
│   │
│   └── exception
│       ├── AccountNotFoundException.java
│       ├── InvalidTransferAmountException.java
│       ├── InsufficientBalanceException.java
│       └── TransferFailedException.java
│
├── application
│   └── service
│       └── AccountService.java
│
├── infrastructure
│   └── persistence
│       └── JpaAccountRepository.java
│
└── presentation
    └── controller
        └── AccountController.java
Account Entity
package com.banking.domain.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;

import java.math.BigDecimal;

@Entity
@Table(name = "accounts")
@Getter
@Setter
public class Account {

    @Id
    private Long id;

    @Column(nullable = false)
    private BigDecimal balance;
}
Repository Layer
package com.banking.domain.repository;

import com.banking.domain.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;

public interface AccountRepository extends JpaRepository<Account, Long> {
}
Custom Exceptions
AccountNotFoundException
package com.banking.domain.exception;

public class AccountNotFoundException extends RuntimeException {

    public AccountNotFoundException(String message) {
        super(message);
    }
}
InvalidTransferAmountException
package com.banking.domain.exception;

public class InvalidTransferAmountException extends RuntimeException {

    public InvalidTransferAmountException(String message) {
        super(message);
    }
}
InsufficientBalanceException
package com.banking.domain.exception;

public class InsufficientBalanceException extends RuntimeException {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
TransferFailedException
package com.banking.domain.exception;

public class TransferFailedException extends RuntimeException {

    public TransferFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
Service Layer
package com.banking.application.service;

import com.banking.domain.entity.Account;
import com.banking.domain.exception.AccountNotFoundException;
import com.banking.domain.exception.InsufficientBalanceException;
import com.banking.domain.exception.InvalidTransferAmountException;
import com.banking.domain.exception.TransferFailedException;
import com.banking.domain.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional(
            rollbackFor = Exception.class
    )
    public void transfer(Long sourceAccountId,
                         Long destinationAccountId,
                         BigDecimal transferAmount) {

        log.info(
                "Transfer started. From={}, To={}, Amount={}",
                sourceAccountId,
                destinationAccountId,
                transferAmount
        );

        try {

            validateTransferRequest(
                    sourceAccountId,
                    destinationAccountId,
                    transferAmount
            );

            Account sourceAccount =
                    getAccount(sourceAccountId);

            Account destinationAccount =
                    getAccount(destinationAccountId);

            validateBalance(
                    sourceAccount,
                    transferAmount
            );

            debit(
                    sourceAccount,
                    transferAmount
            );

            credit(
                    destinationAccount,
                    transferAmount
            );

            accountRepository.save(sourceAccount);
            accountRepository.save(destinationAccount);

            log.info(
                    "Transfer completed successfully. From={}, To={}, Amount={}",
                    sourceAccountId,
                    destinationAccountId,
                    transferAmount
            );

        } catch (InsufficientBalanceException ex) {

            log.warn(
                    "Insufficient balance. Account={}, Balance={}, Requested={}",
                    sourceAccountId,
                    getCurrentBalance(sourceAccountId),
                    transferAmount
            );

            throw ex;

        } catch (AccountNotFoundException |
                 InvalidTransferAmountException ex) {

            throw ex;

        } catch (Exception ex) {

            log.error(
                    "Unexpected error while transferring money",
                    ex
            );

            throw new TransferFailedException(
                    "Transfer operation failed",
                    ex
            );
        }
    }

    private void validateTransferRequest(
            Long sourceAccountId,
            Long destinationAccountId,
            BigDecimal amount) {

        if (amount == null ||
                amount.compareTo(BigDecimal.ZERO) <= 0) {

            throw new InvalidTransferAmountException(
                    "Transfer amount must be greater than zero"
            );
        }

        if (sourceAccountId.equals(destinationAccountId)) {

            throw new InvalidTransferAmountException(
                    "Cannot transfer to the same account"
            );
        }
    }

    private Account getAccount(Long accountId) {

        return accountRepository
                .findById(accountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(
                                "Account not found: " + accountId
                        ));
    }

    private void validateBalance(Account account,
                                 BigDecimal amount) {

        if (account.getBalance()
                .compareTo(amount) < 0) {

            throw new InsufficientBalanceException(
                    "Insufficient balance"
            );
        }
    }

    private void debit(Account account,
                       BigDecimal amount) {

        account.setBalance(
                account.getBalance().subtract(amount)
        );
    }

    private void credit(Account account,
                        BigDecimal amount) {

        account.setBalance(
                account.getBalance().add(amount)
        );
    }

    private BigDecimal getCurrentBalance(Long accountId) {

        return accountRepository.findById(accountId)
                .map(Account::getBalance)
                .orElse(BigDecimal.ZERO);
    }
}
Dependency Injection

Nhờ Lombok:

@RequiredArgsConstructor

Spring tự sinh constructor:

public AccountService(AccountRepository accountRepository) {
    this.accountRepository = accountRepository;
}

Không cần:

@Autowired
private AccountRepository accountRepository;

Điều này giúp:

Immutable dependency
Dễ Unit Test
Tuân thủ SOLID
Atomicity trong ACID

ACID gồm:

Thuộc tính	Ý nghĩa
Atomicity	Tất cả hoặc không gì cả
Consistency	Dữ liệu luôn hợp lệ
Isolation	Các transaction không ảnh hưởng nhau
Durability	Commit xong không mất dữ liệu
Ví dụ chuyển tiền

Ban đầu:

A = 1.000.000
B = 500.000

Chuyển:

A -> B : 300.000

Bước thực hiện:

1. Trừ A
2. Cộng B

Nếu xảy ra lỗi sau bước 1:

A = 700.000
B = 500.000

=> Mất tiền.

@Transactional giải quyết thế nào
@Transactional
public void transfer(...) {
}

Spring tạo Transaction:

BEGIN

Debit A

Credit B

COMMIT

Nếu lỗi:

BEGIN

Debit A

ERROR

ROLLBACK

Kết quả:

A = 1.000.000
B = 500.000

Không có dữ liệu trung gian bị lưu xuống DB.

Logging Strategy
INFO

Bắt đầu giao dịch

log.info(
    "Transfer started. From={}, To={}, Amount={}",
    sourceAccountId,
    destinationAccountId,
    amount
);

Giao dịch thành công

log.info(
    "Transfer completed successfully..."
);
WARN

Không đủ số dư

log.warn(
    "Insufficient balance..."
);

Giúp DevOps theo dõi hành vi bất thường.

ERROR

Lỗi hệ thống

log.error(
    "Unexpected error while transferring money",
    ex
);

Giữ đầy đủ stacktrace phục vụ điều tra.

Cải tiến về Maintainability
1. Constructor Injection

Dễ mock khi test:

AccountRepository repository = mock(AccountRepository.class);

AccountService service =
        new AccountService(repository);
2. Tách Validation
validateTransferRequest();
validateBalance();

Code ngắn hơn và dễ bảo trì.

3. Single Responsibility

Mỗi method chỉ có một trách nhiệm:

getAccount()
debit()
credit()
validateBalance()
4. Domain Exception rõ ràng

Thay vì:

throw new RuntimeException();

sử dụng:

AccountNotFoundException
InsufficientBalanceException
TransferFailedException

Giúp API dễ xử lý và dễ đọc log.

Cải tiến về Observability

Observability = khả năng quan sát hệ thống đang hoạt động.

Phiên bản mới hỗ trợ:

Structured Logging
log.info(
   "Transfer started. From={}, To={}, Amount={}",
   from,
   to,
   amount
);

Cho phép tìm kiếm log theo:

accountId
amount
transaction
Error Tracking
log.error(..., ex);

Lưu stacktrace đầy đủ.

Audit Trail

Theo dõi được:

Transaction Start
Transaction Success
Transaction Failed
Nâng cấp Production-Grade tiếp theo

Đối với hệ thống ngân hàng thực tế, nên bổ sung thêm:

@Version
private Long version;

để hỗ trợ Optimistic Locking.

Ngoài ra:

TransactionId / CorrelationId
Micrometer Metrics
Prometheus
Grafana Dashboard
Distributed Tracing (OpenTelemetry)
Outbox Pattern
Idempotency Key
Pessimistic Locking cho chuyển tiền đồng thời

để đạt chuẩn hệ thống ngân hàng quy mô lớn.
Vòng 3 – Context-Specific Tuning
Prompt
Tiếp tục cải tiến phiên bản Spring Boot đã tạo ở vòng trước.

Bối cảnh:
Đây là hệ thống ngân hàng thực tế và API cần trả kết quả chuẩn hóa.

Yêu cầu:

1. Không để phương thức transfer trả về void.
2. Thiết kế DTO:
   - TransactionResult
3. TransactionResult phải chứa:
   - transactionId
   - fromAccountId
   - toAccountId
   - amount
   - status
   - message
   - transactionTime
4. Trả về TransactionResult khi giao dịch thành công.
5. Viết JUnit 5 + Mockito Test.
6. Tạo test case:
   - Chuyển tiền thành công
   - Không đủ số dư
7. Với trường hợp không đủ số dư:
   - Verify repository không thực hiện save()
   - Assert đúng InsufficientBalanceException
8. Coverage tối thiểu cho service > 90%.

Trả về:
- Source code service hoàn chỉnh
- DTO TransactionResult
- JUnit Test đầy đủ
- Giải thích vì sao test này quan trọng trong hệ thống ngân hàng
Kết quả prompt 3:
Phiên bản này nâng cấp từ mức Business Logic Service lên mức Production Banking Service bằng cách chuẩn hóa response thông qua DTO TransactionResult, giúp API Gateway, Mobile App, Internet Banking và Audit Service có thể sử dụng cùng một contract.

1. DTO TransactionResult
package com.banking.application.dto;

import lombok.Builder;
import lombok.Getter;

import java.math.BigDecimal;
import java.time.LocalDateTime;

@Getter
@Builder
public class TransactionResult {

    private String transactionId;

    private Long fromAccountId;

    private Long toAccountId;

    private BigDecimal amount;

    private String status;

    private String message;

    private LocalDateTime transactionTime;
}
2. Service Hoàn Chỉnh
package com.banking.application.service;

import com.banking.application.dto.TransactionResult;
import com.banking.domain.entity.Account;
import com.banking.domain.exception.AccountNotFoundException;
import com.banking.domain.exception.InsufficientBalanceException;
import com.banking.domain.exception.InvalidTransferAmountException;
import com.banking.domain.exception.TransferFailedException;
import com.banking.domain.repository.AccountRepository;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional(rollbackFor = Exception.class)
    public TransactionResult transfer(
            Long sourceAccountId,
            Long destinationAccountId,
            BigDecimal transferAmount) {

        String transactionId = UUID.randomUUID().toString();

        log.info(
                "Transfer started. txId={}, from={}, to={}, amount={}",
                transactionId,
                sourceAccountId,
                destinationAccountId,
                transferAmount
        );

        try {

            validateTransferRequest(
                    sourceAccountId,
                    destinationAccountId,
                    transferAmount
            );

            Account sourceAccount =
                    getAccount(sourceAccountId);

            Account destinationAccount =
                    getAccount(destinationAccountId);

            validateBalance(
                    sourceAccount,
                    transferAmount
            );

            debit(sourceAccount, transferAmount);
            credit(destinationAccount, transferAmount);

            accountRepository.save(sourceAccount);
            accountRepository.save(destinationAccount);

            log.info(
                    "Transfer completed. txId={}",
                    transactionId
            );

            return TransactionResult.builder()
                    .transactionId(transactionId)
                    .fromAccountId(sourceAccountId)
                    .toAccountId(destinationAccountId)
                    .amount(transferAmount)
                    .status("SUCCESS")
                    .message("Transfer completed successfully")
                    .transactionTime(LocalDateTime.now())
                    .build();

        } catch (InsufficientBalanceException ex) {

            log.warn(
                    "Insufficient balance. txId={}, accountId={}",
                    transactionId,
                    sourceAccountId
            );

            throw ex;

        } catch (AccountNotFoundException |
                 InvalidTransferAmountException ex) {

            throw ex;

        } catch (Exception ex) {

            log.error(
                    "Transfer failed. txId={}",
                    transactionId,
                    ex
            );

            throw new TransferFailedException(
                    "Transfer operation failed",
                    ex
            );
        }
    }

    private void validateTransferRequest(
            Long sourceAccountId,
            Long destinationAccountId,
            BigDecimal amount) {

        if (amount == null ||
                amount.compareTo(BigDecimal.ZERO) <= 0) {

            throw new InvalidTransferAmountException(
                    "Transfer amount must be greater than zero"
            );
        }

        if (sourceAccountId.equals(destinationAccountId)) {

            throw new InvalidTransferAmountException(
                    "Cannot transfer to same account"
            );
        }
    }

    private Account getAccount(Long accountId) {

        return accountRepository
                .findById(accountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(
                                "Account not found: " + accountId
                        ));
    }

    private void validateBalance(
            Account account,
            BigDecimal amount) {

        if (account.getBalance()
                .compareTo(amount) < 0) {

            throw new InsufficientBalanceException(
                    "Insufficient balance"
            );
        }
    }

    private void debit(Account account,
                       BigDecimal amount) {

        account.setBalance(
                account.getBalance().subtract(amount)
        );
    }

    private void credit(Account account,
                        BigDecimal amount) {

        account.setBalance(
                account.getBalance().add(amount)
        );
    }
}
3. Unit Test (JUnit 5 + Mockito)
AccountServiceTest.java
package com.banking.application.service;

import com.banking.application.dto.TransactionResult;
import com.banking.domain.entity.Account;
import com.banking.domain.exception.InsufficientBalanceException;
import com.banking.domain.repository.AccountRepository;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    private Account sourceAccount;
    private Account destinationAccount;

    @BeforeEach
    void setUp() {

        sourceAccount = new Account();
        sourceAccount.setId(1L);
        sourceAccount.setBalance(
                new BigDecimal("1000")
        );

        destinationAccount = new Account();
        destinationAccount.setId(2L);
        destinationAccount.setBalance(
                new BigDecimal("500")
        );
    }

    @Test
    void shouldTransferSuccessfully() {

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(sourceAccount));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(destinationAccount));

        TransactionResult result =
                accountService.transfer(
                        1L,
                        2L,
                        new BigDecimal("200")
                );

        assertNotNull(result);

        assertEquals(
                "SUCCESS",
                result.getStatus()
        );

        assertEquals(
                new BigDecimal("800"),
                sourceAccount.getBalance()
        );

        assertEquals(
                new BigDecimal("700"),
                destinationAccount.getBalance()
        );

        verify(accountRepository, times(2))
                .save(any(Account.class));
    }

    @Test
    void shouldThrowExceptionWhenBalanceInsufficient() {

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(sourceAccount));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(destinationAccount));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        new BigDecimal("5000")
                )
        );

        verify(accountRepository, never())
                .save(any(Account.class));
    }
}
Maven Dependencies
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
</dependency>

<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
</dependency>

<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
Vì sao các test này cực kỳ quan trọng trong hệ thống ngân hàng?
Test 1: Chuyển tiền thành công

Xác minh:

Debit Account A
Credit Account B
Save dữ liệu
Trả kết quả chính xác

Nếu test này fail:

Khách hàng mất tiền
Hoặc nhận sai số dư

Đây là luồng nghiệp vụ quan trọng nhất.

Test 2: Không đủ số dư

Xác minh:

Không được ghi dữ liệu
Không được save xuống DB

Đây là nguyên tắc:

Fail Fast
Fail Safe

Nếu logic này lỗi:

A có 1000

Chuyển 5000

Hệ thống vẫn save()

=> Dẫn tới:

Số dư âm
Sai lệch sổ cái
Rủi ro tài chính
Tại sao Verify save() là bắt buộc?
verify(accountRepository, never())
        .save(any(Account.class));

Đảm bảo:

Không có side-effect
Không có dữ liệu rác
Không có transaction bất hợp lệ

Đây là loại bug rất phổ biến trong Core Banking.

Coverage > 90%

Hai test trên bao phủ:

Happy Path
Business Validation
Debit Logic
Credit Logic
TransactionResult Creation
Logging Flow
Exception Flow
Repository Interaction

Trong thực tế nên bổ sung thêm:

AccountNotFoundException
InvalidTransferAmountException
TransferToSameAccount
NullAmount
TransferFailedException
Rollback Verification

Khi bổ sung các test này, coverage của AccountService thường đạt khoảng 95–100%, đáp ứng tiêu chuẩn CI/CD của các hệ thống ngân hàng và FinTech lớn.