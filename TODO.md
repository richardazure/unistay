# UniStay Focused Implementation Plan

## Objective
Complete the focused set of high-value work approved by the user:
1. Fix the timezone bug that breaks paid-booking decisions/refunds.
2. Complete student cancellation of PAID bookings with refund-request flow.
3. Finish the in-progress Owner Approval Escalation system (TODO steps 7-12).

## Steps
- [x] Step 1: Fix timezone bug in services.py::decide() (use as_utc before paid_at subtraction)
- [x] Step 2: Expand BookingService.cancel() to support paid statuses + refund-request
- [x] Step 3: Add student route + template action to cancel paid booking / request refund
- [x] Step 4: owner.py bookings urgency UI data
- [x] Step 5: admin.py escalation routes (super_admin_required)
- [x] Step 6: Templates (owner/bookings.html, admin/escalations.html, admin/escalation_detail.html, admin sidebar, dashboard card)
- [x] Step 7: app/commands.py add process-owner-approvals CLI
- [x] Step 8: tests/test_app.py new tests
- [ ] Step 9: pytest + app boot verification
