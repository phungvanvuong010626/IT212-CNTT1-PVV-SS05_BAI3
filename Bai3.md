BÀI 3: ĐỌC HIỂU & DÒ LỖI QUA PROMPT (ROBUSTNESS & MAINTAINABILITY)

1. Phân tích lỗ hổng của mã nguồn ban đầu

Đoạn code có nhiều vấn đề nghiêm trọng nếu triển khai trên môi trường Production:

1. Thiếu Validation dữ liệu
   Không kiểm tra tài khoản nguồn hoặc đích có tồn tại hay không.
   Không kiểm tra số tiền chuyển có lớn hơn 0.
   Không kiểm tra số dư tài khoản nguồn có đủ để chuyển.
2. Không đảm bảo Transaction (ACID)
   Nếu lưu tài khoản nguồn thành công nhưng lưu tài khoản đích thất bại thì dữ liệu sẽ không nhất quán.
   Vi phạm tính nguyên tử (Atomicity).
3. Không xử lý Exception
   Có thể phát sinh NullPointerException khi tài khoản không tồn tại.
   Không có Custom Exception để mô tả lỗi nghiệp vụ.
4. Không có Logging
   Không ghi nhận lịch sử giao dịch.
   Khó giám sát và truy vết lỗi khi vận hành thực tế.
5. Chuỗi Prompt cải tiến
   Vòng 1 - Robustness
   Hãy đóng vai trò Senior Java Developer.

Refactor phương thức transfer() theo hướng an toàn hơn.

Yêu cầu:

- Kiểm tra tài khoản nguồn và đích có tồn tại.
- Kiểm tra amount > 0.
- Kiểm tra số dư tài khoản nguồn đủ để chuyển.
- Tạo các Custom Exception:
  - AccountNotFoundException
  - InvalidAmountException
  - InsufficientBalanceException
- Không được để NullPointerException xảy ra.
- Trả về mã nguồn Java hoàn chỉnh.
  Vòng 2 - Maintainability / Clean Code
  Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

- Sử dụng Spring Boot.
- Thêm @Transactional để đảm bảo ACID.
- Sử dụng Lombok và @Slf4j.
- Log các sự kiện:
  - Bắt đầu chuyển tiền.
  - Chuyển tiền thành công.
  - Chuyển tiền thất bại.
- Tuân thủ nguyên tắc Clean Code.
  Vòng 3 - Context Specific Tuning
  Tiếp tục cải tiến mã nguồn.

Yêu cầu:

- Không trả về void.
- Trả về đối tượng TransactionResult.
- Chứa:
  - trạng thái
  - thông điệp
  - số dư còn lại
- Viết JUnit 5 test cho trường hợp:
  - Chuyển tiền thất bại do không đủ số dư.
- Sử dụng Mockito để mock repository.

3.  Mã nguồn Java tối ưu
    @Service
    @RequiredArgsConstructor
    @Slf4j
    public class AccountService {

        private final AccountRepository accountRepository;

        @Transactional
        public TransactionResult transfer(
                Long fromAccountId,
                Long toAccountId,
                double amount) {

            if (amount <= 0) {
                throw new InvalidAmountException(
                        "Amount must be greater than zero");
            }

            Account from = accountRepository
                    .findById(fromAccountId)
                    .orElseThrow(() ->
                            new AccountNotFoundException(
                                    "Source account not found"));

            Account to = accountRepository
                    .findById(toAccountId)
                    .orElseThrow(() ->
                            new AccountNotFoundException(
                                    "Destination account not found"));

            if (from.getBalance() < amount) {
                throw new InsufficientBalanceException(
                        "Insufficient balance");
            }

            log.info(
                    "Transfer started: {} -> {} amount={}",
                    fromAccountId,
                    toAccountId,
                    amount);

            from.setBalance(from.getBalance() - amount);
            to.setBalance(to.getBalance() + amount);

            accountRepository.save(from);
            accountRepository.save(to);

            log.info(
                    "Transfer successful: {} -> {} amount={}",
                    fromAccountId,
                    toAccountId,
                    amount);

            return new TransactionResult(
                    true,
                    "Transfer successful",
                    from.getBalance());
        }

    }
    TransactionResult
    @Data
    @AllArgsConstructor
    @NoArgsConstructor
    public class TransactionResult {

        private boolean success;
        private String message;
        private double remainingBalance;

    }

4.  JUnit Test
    @ExtendWith(MockitoExtension.class)
    class AccountServiceTest {

        @Mock
        private AccountRepository accountRepository;

        @InjectMocks
        private AccountService accountService;

        @Test
        void transfer_ShouldThrowException_WhenBalanceIsInsufficient() {

            Account from = new Account();
            from.setId(1L);
            from.setBalance(1000);

            Account to = new Account();
            to.setId(2L);
            to.setBalance(500);

            when(accountRepository.findById(1L))
                    .thenReturn(Optional.of(from));

            when(accountRepository.findById(2L))
                    .thenReturn(Optional.of(to));

            assertThrows(
                    InsufficientBalanceException.class,
                    () -> accountService.transfer(
                            1L,
                            2L,
                            2000));
        }

    }
    Kết luận

Thông qua 3 vòng Prompt cải tiến:

Robustness: bổ sung validation và custom exception.
Maintainability: thêm @Transactional, Lombok và Logging.
Context-specific Tuning: trả về TransactionResult và bổ sung JUnit Test.

Kết quả là mã nguồn an toàn hơn, dễ bảo trì và phù hợp với môi trường Production.
