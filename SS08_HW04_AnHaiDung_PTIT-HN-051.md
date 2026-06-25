PHẦN 1: PHÁC THẢO CÁC KỊCH BẢN KIỂM THỬ BIÊN (TEST CASES)

1. Đối với TransactionParser:
- Test case 1: Chuỗi JSON đầu vào bị null hoặc rỗng (blank). Kỳ vọng trả về danh sách trống và ghi log cảnh báo.
- Test case 2: Chuỗi JSON sai cấu trúc cú pháp (malformed JSON). Kỳ vọng không gây sập hệ thống, trả về danh sách trống.
- Test case 3: Chuỗi JSON chứa giao dịch có ID bị rỗng hoặc null. Kỳ vọng bỏ qua dòng giao dịch đó.
- Test case 4: Chuỗi JSON chứa số tiền (amount) là chữ "abc", số tiền âm hoặc bằng 0. Kỳ vọng bỏ qua dòng giao dịch lỗi, ghi log lỗi.
- Test case 5: Chuỗi JSON chứa trạng thái (status) không hợp lệ (khác SUCCESS/FAILED). Kỳ vọng bỏ qua dòng lỗi.
- Test case 6: Chuỗi JSON chứa ngày tháng (transactionDate) sai định dạng ISO. Kỳ vọng bỏ qua dòng lỗi.
- Test case 7: Chuỗi JSON hoàn toàn hợp lệ (chứa cả dòng đúng và dòng lỗi đan xen). Kỳ vọng bóc tách và trả về đúng số lượng List<TransactionDTO> hợp lệ.

2. Đối với LedgerBalanceCalculator:
- Test case 1: Danh sách tài khoản (accounts) đầu vào bị null hoặc rỗng. Kỳ vọng trả về 0.0.
- Test case 2: Tên chi nhánh (targetBranch) truyền vào bị null. Kỳ vọng trả về 0.0.
- Test case 3: Danh sách chứa phần tử tài khoản bị null hoặc thông tin chi nhánh không khớp. Kỳ vọng bỏ qua phần tử đó.
- Test case 4: Tài khoản có số dư (balance) nhỏ hơn hoặc bằng 0. Kỳ vọng không cộng dồn vào tổng số dư.
- Test case 5: Lọc với tham số activeOnly = true. Kỳ vọng chỉ cộng dồn tài khoản có status là "ACTIVE".
- Test case 6: Lọc với tham số activeOnly = false. Kỳ vọng cộng dồn tất cả tài khoản thuộc chi nhánh có balance > 0, bất kể trạng thái nào.

---

PHẦN 2: NỘI DUNG PROMPT KIỂM THỬ LOGIC TỐI ƯU CHO AI

Hãy đóng vai trò là một Senior QA Engineer. Hãy viết bộ mã nguồn kiểm thử đơn vị (Unit Test) toàn diện cho hai class TransactionParser và LedgerBalanceCalculator dựa trên các yêu cầu sau:

1. Công nghệ sử dụng: Sử dụng JUnit 5 (Jupiter) và thư viện Mockito để thực hiện mock các dependencies. Sử dụng các annotation chuẩn như @Mock, @InjectMocks, @ExtendWith(MockitoExtension.class).

2. Kịch bản kiểm thử (Test Cases): Phải bao phủ toàn bộ các trường hợp dữ liệu biên đã phác thảo:
- Đối với TransactionParserTest: Kiểm thử chuỗi JSON rỗng, JSON vỡ cấu trúc, JSON lỗi trường dữ liệu (id null, amount âm, amount là chữ "abc", status lạ, date sai format) và chuỗi JSON hỗn hợp hợp lệ.
- Đối với LedgerBalanceCalculatorTest: Kiểm thử danh sách tài khoản null/rỗng, tài khoản chứa giá trị null, tài khoản có số dư <= 0, kiểm thử cơ chế lọc chính xác khi activeOnly = true và activeOnly = false.

3. Ràng buộc đầu ra: Mã nguồn JUnit 5 viết sạch, tường minh, có sử dụng @DisplayName bằng tiếng Việt để mô tả rõ ràng mục đích của từng test case.

---

PHẦN 3: MINH CHỨNG CHẠY THỰC TẾ (PHẢN HỒI CỦA AI)

[BẮT ĐẦU PHẢN HỒI CỦA AI]

MÃ NGUỒN UNIT TEST CHO TRANSACTIONPARSER

package com.securebank.parser;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
public class TransactionParserTest {

    @InjectMocks
    private TransactionParser transactionParser;

    @Test
    @DisplayName("Test chuoi JSON thô bi null hoac rong - Ky vong tra ve list trong")
    public void testParseTransactions_WhenRawJsonIsNullOrEmpty_ShouldReturnEmptyList() {
        List<TransactionDTO> resultNull = transactionParser.parseTransactions(null);
        List<TransactionDTO> resultEmpty = transactionParser.parseTransactions("   ");

        assertTrue(resultNull.isEmpty());
        assertTrue(resultEmpty.isEmpty());
    }

    @Test
    @DisplayName("Test chuoi JSON sai cu phap - Ky vong khong sap và tra ve list trong")
    public void testParseTransactions_WhenMalformedJson_ShouldReturnEmptyList() {
        String malformedJson = "{ [ invalid json structure ";
        List<TransactionDTO> result = transactionParser.parseTransactions(malformedJson);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON chua cac dong loi bien - Ky vong bo qua dong loi va lay dong dung")
    public void testParseTransactions_WithEdgeCaseErrors_ShouldSkipErrorsAndReturnValid() {
        String mixedJson = "[" +
                "{\"id\":\"TX001\",\"amount\":\"150.00\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-06-25T10:15:30\"}," + 
                "{\"id\":\"\",\"amount\":\"200.00\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-06-25T10:15:30\"}," + 
                "{\"id\":\"TX003\",\"amount\":\"-50.00\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-06-25T10:15:30\"}," + 
                "{\"id\":\"TX004\",\"amount\":\"abc\",\"status\":\"SUCCESS\",\"transactionDate\":\"2026-06-25T10:15:30\"}," + 
                "{\"id\":\"TX005\",\"amount\":\"300.00\",\"status\":\"INVALID_STATUS\",\"transactionDate\":\"2026-06-25T10:15:30\"}," + 
                "{\"id\":\"TX006\",\"amount\":\"400.00\",\"status\":\"FAILED\",\"transactionDate\":\"sai-dinh-dang-ngay\"}" + 
                "]";

        List<TransactionDTO> result = transactionParser.parseTransactions(mixedJson);

        assertEquals(1, result.size());
        TransactionDTO validTx = result.get(0);
        assertEquals("TX001", validTx.id());
        assertEquals(new BigDecimal("150.00"), validTx.amount());
        assertEquals("SUCCESS", validTx.status());
    }
}

MÃ NGUỒN UNIT TEST CHO LEDGERBALANCECALCULATOR

package com.securebank.service;

import com.securebank.model.Account;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.ArrayList;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
public class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    @Test
    @DisplayName("Test danh sach tai khoan null hoac rong - Ky vong tra ve 0.0")
    public void testCalculateBranchBalance_WhenAccountsNullOrEmpty_ShouldReturnZero() {
        double resultNull = calculator.calculateBranchBalance(null, "HANOI", true);
        double resultEmpty = calculator.calculateBranchBalance(new ArrayList<>(), "HANOI", true);

        assertEquals(0.0, resultNull);
        assertEquals(0.0, resultEmpty);
    }

    @Test
    @DisplayName("Test khi activeOnly la true - Ky vong chi tinh cac tai khoan ACTIVE va balance > 0")
    public void testCalculateBranchBalance_WhenActiveOnlyTrue_ShouldSumOnlyActivePositiveBalances() {
        List<Account> accounts = List.of(
            new Account("ACC01", "HANOI", "ACTIVE", 1000.0),
            new Account("ACC02", "HANOI", "PENDING", 2000.0), 
            new Account("ACC03", "HANOI", "ACTIVE", -500.0),  
            new Account("ACC04", "SAIGON", "ACTIVE", 5000.0)   
        );

        double total = calculator.calculateBranchBalance(accounts, "HANOI", true);

        assertEquals(1000.0, total);
    }

    @Test
    @DisplayName("Test khi activeOnly la false - Ky vong tinh tat ca tai khoan thuoc chi nhanh co balance > 0")
    public void testCalculateBranchBalance_WhenActiveOnlyFalse_ShouldSumAllPositiveBalancesInBranch() {
        List<Account> accounts = List.of(
            new Account("ACC01", "HANOI", "ACTIVE", 1000.0),
            new Account("ACC02", "HANOI", "PENDING", 2000.0),
            new Account("ACC03", "HANOI", "CLOSED", 0.0),     
            new Account("ACC04", "SAIGON", "ACTIVE", 5000.0)  
        );

        double total = calculator.calculateBranchBalance(accounts, "HANOI", false);

        assertEquals(3000.0, total);
    }
}

[KẾT THÚC PHẢN HỒI CỦA AI]