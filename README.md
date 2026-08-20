<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Send Money PIN Prompt</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #f4f6f8;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .modal-card {
      background: #ffffff;
      padding: 28px 24px;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.08);
      width: 100%;
      max-width: 320px;
      text-align: center;
    }

    .transfer-details {
      margin-bottom: 20px;
    }

    .amount {
      font-size: 28px;
      font-weight: 700;
      color: #111827;
      margin: 4px 0;
    }

    .recipient {
      font-size: 14px;
      color: #6b7280;
    }

    .pin-container {
      display: flex;
      justify-content: center;
      gap: 12px;
      margin: 24px 0;
    }

    .pin-digit {
      width: 48px;
      height: 52px;
      font-size: 22px;
      font-weight: 600;
      text-align: center;
      border: 1.5px solid #d1d5db;
      border-radius: 8px;
      outline: none;
      transition: all 0.2s ease;
    }

    .pin-digit:focus {
      border-color: #2563eb;
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
    }

    .confirm-btn {
      width: 100%;
      padding: 14px;
      background: #2563eb;
      color: #ffffff;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s ease;
    }

    .confirm-btn:disabled {
      background: #9ca3af;
      cursor: not-allowed;
    }

    .error-msg {
      color: #dc2626;
      font-size: 13px;
      margin-top: 12px;
      min-height: 18px;
    }
  </style>
</head>
<body>

<div class="modal-card">
  <div class="transfer-details">
    <p class="recipient">Sending to <strong>Alex Smith</strong></p>
    <p class="amount">$150.00</p>
  </div>

  <p style="font-size: 14px; color: #374151; margin-bottom: 0;">Enter your 4-digit PIN</p>

  <div class="pin-container" id="pinInputs">
    <input type="password" maxlength="1" class="pin-digit" inputmode="numeric" />
    <input type="password" maxlength="1" class="pin-digit" inputmode="numeric" />
    <input type="password" maxlength="1" class="pin-digit" inputmode="numeric" />
    <input type="password" maxlength="1" class="pin-digit" inputmode="numeric" />
  </div>

  <button class="confirm-btn" id="confirmBtn" disabled>Confirm Payment</button>
  <div class="error-msg" id="errorMsg"></div>
</div>

<script>
  const inputs = document.querySelectorAll('.pin-digit');
  const confirmBtn = document.getElementById('confirmBtn');
  const errorMsg = document.getElementById('errorMsg');
  const CORRECT_PIN = "1234"; // Replace with your actual backend validation call

  inputs.forEach((input, index) => {
    // Handle typing and auto-advancing
    input.addEventListener('input', (e) => {
      const value = e.target.value;
      if (value && index < inputs.length - 1) {
        inputs[index + 1].focus();
      }
      checkPinComplete();
    });

    // Handle backspace navigation
    input.addEventListener('keydown', (e) => {
      if (e.key === 'Backspace' && !input.value && index > 0) {
        inputs[index - 1].focus();
      }
    });
  });

  function getEnteredPin() {
    return Array.from(inputs).map(input => input.value).join('');
  }

  function checkPinComplete() {
    const pin = getEnteredPin();
    confirmBtn.disabled = pin.length !== 4;
    errorMsg.innerText = '';
  }

  confirmBtn.addEventListener('click', () => {
    const enteredPin = getEnteredPin();
    
    if (enteredPin === CORRECT_PIN) {
      alert("Payment Successful!");
      // Insert backend API logic or success redirect here
    } else {
      errorMsg.innerText = "Incorrect PIN. Please try again.";
      inputs.forEach(input => input.value = '');
      inputs[0].focus();
      confirmBtn.disabled = true;
    }
  });
</script>

</body>
</html>

