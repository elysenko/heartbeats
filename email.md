enabled: true
cron: 0 9..17 * * 1-5
timezone: America/Denver
pre-check: python3 /home/ubuntu/email-agent/fetch-recent.py

---

Run this command and review its output:

  python3 /home/ubuntu/email-agent/fetch-recent.py

Based on the output, tell the user which emails need their attention, with a one-line reason per email. Skip automated notifications, mailing lists, no-reply senders, and receipts unless the content seems important. Keep the response brief — this is an hourly check-in, not a detailed report.
