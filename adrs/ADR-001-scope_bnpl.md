# ADR-001: Phạm vi phân tích & ngưỡng bằng chứng cho 'BNPL'
- **Status:** `AUTO_DRAFT`
- **Updated:** 2026-12-01T03:24:49.917051

## Context
Chạy Recognition ở chế độ Zero-Stop trên 15 nguồn từ kho tri thức.

## Decision
Ưu tiên giải quyết mâu thuẫn bằng Hierarchy of Evidence (Tier 1 trọng số 3.0 > Tier 2 = 2.0 > Tier 3 = 1.0) và tách riêng HYPOTHESIS khỏi FACT/SYNTHESIS.

## Consequences
Giảm thiên kiến xác nhận; mọi thuật ngữ/ADR tự sinh giữ ở AUTO_DRAFT tới khi được khóa thủ công.
