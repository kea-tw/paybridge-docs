# Issuing an invoice by link

The Merchant portal offers two ways to pay an invoice: a payment link and a QR code. The buyer, a legal entity, pays the invoice from their online banking.

- **Payment link**: a unique URL that opens a secure payment page.
- **QR code**: an image with the payment details. The buyer scans it in online banking or with a phone camera.

!!! info "About the interface language"
    The Merchant portal interface is in Russian. In this guide, interface elements are given in English, followed by the original Russian label in parentheses.

## Creating a link

![List of payment links](images/links-list.png)

*Figure 1. The Payment links section*

1. In the left menu, open **Payment links** (*Платёжные ссылки*) and click **Create link** (*Создать ссылку*) (1).

![New payment link form](images/link-create.png)

*Figure 2. The new link form*

2. In the **Amount** (*Сумма*) field (1), enter the amount in rubles and kopecks, for example *150 000,00*.
3. Fill in the **Payment purpose** (*Назначение платежа*) field (2). It usually contains the invoice number and date. The maximum length is 210 characters.
4. Select the link's **Validity period** (*Срок действия*) (3): *15 minutes*, *1 hour*, *12 hours*, or *24 hours*. The default is *24 hours*. When the period ends, the link stops working.
5. Click **Create** (*Создать*) (4).

## Sending the link to the buyer

![Created payment link with a QR code](images/link-created.png)

*Figure 3. The created link*

The page of the created link opens. The status and validity period are shown at the top (1), followed by the QR code, amount, payment purpose, and payment link.

- To download the QR code, click **Download QR code** (*Скачать QR-код*) (2). You can insert the QR code into an invoice or a document, or send it to the buyer.
- To copy the link, click **Copy** (*Копировать*) (3). You can send the link to the buyer, for example by email.

## Link statuses

The link status is shown in the **Status** (*Статус*) column (2) in Figure 1.

| Status | Meaning | What to do |
| --- | --- | --- |
| Active (*Активна*) | The link has been created and is awaiting payment. | Send the link or QR code to the buyer and wait for the payment. |
| Paid (*Оплачена*) | The buyer has paid the invoice by the link. | You can view the payment details in the **Payments** (*Платежи*) section. |
| Expired (*Истекла*) | The link has expired and can no longer be used for payment. | Create a new link. |

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The **Create** button is disabled | Make sure the **Amount** and **Payment purpose** fields are filled in. If the button is still disabled, refresh the page. If that doesn't help, contact your portal administrator. |
| The buyer says the link doesn't open | Check the link status. If the link has expired, create a new one. If the link is active, make sure the buyer received the complete link, or send the QR code instead. |
| The buyer has paid, but the link is still Active | Wait a few minutes and refresh the page. If the status hasn't changed, contact your portal administrator. |
