# Лабораторная работа №3. Принципы проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| **Учащийся** | Голованов Максим Алексеевич |
| **Группа** | РИС-23-4 |
| **Вариант** | 28. Платформа для прозрачных сборов пожертвований |
| **Ссылка на работу №1** | https://github.com/andbagrad/PAPS/blob/main/Lab%20Work%201/docs/lab1.md |
| **Ссылка на работу №2** | https://github.com/andbagrad/PAPS/tree/main/Lab%20Work%202/docs/lab2.md |
| **Хранилище** | https://github.com/andbagrad/PAPS |
| **Выбранный вариант использования** | UC-02 [FR-02] Внесение разового и регулярного пожертвования |

**Тема:** Использование принципов проектирования на уровне методов и классов.

**Цель:** Получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

---

## Краткое описание выбранного варианта использования

Выбран сценарий **UC-02 [FR-02] «Внесение разового и регулярного пожертвования»**, как наиболее насыщенный деловой логикой. Сценарий охватывает проверку статуса и лимита кампании, доменные правила антифрода, выбор стратегии платежа (разовый или регулярный), интеграцию с платёжным шлюзом, сохранение транзакции в БД и публикацию события для асинхронного воркера (уведомление и генерация квитанции). В сценарии участвуют компоненты контейнера `Backend API`: `API Controllers`, `Donation Processing Service`, `Anti-Fraud Domain Rules`, `Repositories`, `Payment Gateway Adapter`, `Job Publisher`, а также внешний платёжный шлюз и `PostgreSQL`.

---

## Оглавление

1. [Диаграмма контейнеров](#1-диаграмма-контейнеров)
2. [Диаграмма компонентов](#2-диаграмма-компонентов)
3. [Диаграмма последовательностей](#3-диаграмма-последовательностей)
4. [Модель базы данных](#4-модель-базы-данных)
5. [Применение основных принципов разработки](#5-применение-основных-принципов-разработки)

---

## 1. Диаграмма контейнеров

На диаграмме контейнеров из ЛР №2 детализируется контейнер **`Backend API`** (Node.js 20 / NestJS), внутри которого проходит сквозной срез обработки пожертвования. На версии диаграммы для ЛР №3 явно выделены: контейнер `Backend API`, `Web SPA`, `PostgreSQL 16`, `Redis 7 / BullMQ`, `S3 Object Storage` и внешний `Платёжный шлюз (ЮKassa / CloudPayments)`.

![Диаграмма контейнеров](./diagrams/containers.png)

*Детализируемый контейнер:* **`Backend API [Node.js 20 / NestJS]`**.

---

## 2. Диаграмма компонентов

На диаграмме компонентов контейнера `Backend API` из ЛР №2 выделены компоненты, через которые проходит сквозной срез UC-02: `API Controllers`, `Auth & RBAC Guard`, `Donation Processing Service`, `Anti-Fraud Domain Rules`, `Repositories`, `Payment Gateway Adapter`, `Job Publisher`, а также смежные `Campaign Management Service` и `Object Storage Adapter`.

![Диаграмма компонентов](./diagrams/components.png)

| № | Компонент | Роль | Функциональное требование | Файл с кодом |
|---|---|---|---|---|
| [1] | `API Controllers` (`DonationController`) | Controller / API Layer | FR-02 | `src/api/DonationController.ts` |
| [2] | `Auth & RBAC Guard` | Security / Cross-cutting | Все FR | `src/api/guards/RbacGuard.ts` |
| [3] | `Donation Processing Service` | Application Service | FR-02 | `src/application/DonationService.ts` |
| [4] | `Anti-Fraud Domain Rules` | Domain Service | FR-07 | `src/domain/antifraud/AntiFraudService.ts` |
| [5] | `Campaign` (доменная модель) | Domain Model | FR-01, FR-02 | `src/domain/Campaign.ts` |
| [6] | `Repositories` | Repository | — | `src/application/ports/ICampaignRepository.ts`, `IDonationRepository.ts`, `src/infrastructure/repositories/*.ts` |
| [7] | `Payment Gateway Adapter` | Integration Adapter | FR-02 | `src/application/ports/IPaymentGateway.ts`, `src/infrastructure/payment/YooKassaAdapter.ts` |
| [8] | `Job Publisher` | Event / Message Producer | FR-02, FR-05, FR-08 | `src/application/ports/IEventPublisher.ts`, `src/infrastructure/queue/BullMqEventPublisher.ts` |
| [9] | `Donation` (доменная модель) | Domain Model | FR-02 | `src/domain/Donation.ts` |

---

## 3. Диаграмма последовательностей

Диаграмма последовательности описывает полный жизненный цикл запроса `POST /api/v1/donations` для UC-02: от вызова в `Web SPA` до ответа контроллера. Используются действительные компоненты C4 (`DonationController`, `DonationService`, `Campaign`, `Anti-Fraud Domain Rules`, `DonationRepository`, `PaymentGatewayAdapter`, `EventPublisher`, `PostgreSQL`, `Платёжный шлюз`). Для каждого вызова указаны методы с параметрами и возвращаемые значения; предусмотрены ветви `alt` для неактивной/исчерпанной кампании, отказа платёжного шлюза и `opt` для регулярного пожертвования (создание подписки).

![Диаграмма последовательности](./diagrams/sequence-donation.png)

**Пояснения к сценарию:**

1. `Web SPA` отправляет `POST /api/v1/donations` с `DonationRequestDto` (`campaignId`, `amount`, `currency`, `type`, `paymentMethodToken`, `idempotencyKey`).
2. `DonationController` валидирует DTO и вызывает `DonationService.processDonation(command: DonationCommand)`.
3. Сервис получает кампанию через `ICampaignRepository.findById(campaignId)` и вызывает доменный метод `campaign.assertCanAcceptDonation(amount: Money)`. При нарушении инварианта выбрасывается `DomainError`, и контроллер возвращает `409 Conflict` (ветка `alt`).
4. `Anti-Fraud Domain Rules` (`AntiFraudService.checkDonation(campaign, amount)`) проверяет подозрительные признаки. При срабатывании правила возвращается отказ `422 Unprocessable Entity` (ветка `alt`).
5. `DonationService` выбирает стратегию платежа (`OneTimePaymentStrategy` или `RecurringPaymentStrategy`) и вызывает `IPaymentGateway.initiatePayment(PaymentRequest)`. `YooKassaAdapter` выполняет `HTTPS/REST`-запрос к платёжному шлюзу. При отказе шлюза (`PaymentGatewayError`) контроллер возвращает `402 Payment Required`, а неуспешная попытка фиксируется в БД (ветка `alt`).
6. При успехе `DonationRepository.save(donation)` сохраняет сущность в `PostgreSQL`; при регулярном типе дополнительно создаётся запись подписки (`opt`).
7. `EventPublisher.publish(new DonationCreatedEvent(donation.id, campaignId, donorId))` отправляет задачу в `Redis / BullMQ` для асинхронного воркера (уведомление и генерация квитанции).
8. Контроллер возвращает `201 Created` с `DonationResponseDto` (`donationId`, `status`, `receiptUrl`).

---

## 4. Модель базы данных

Модель спроектирована для хранения пользователей, профилей НКО, кампаний, пожертвований, подписок и отчётности. Используется реляционная СУБД **PostgreSQL 16** (обосновано в ЛР №2: транзакционность, внешние ключи, поддержка JSONB при необходимости и низкая стоимость эксплуатации).

![Базы данных](./diagrams/erd-db.png)

**Сущности и ключевые атрибуты:**

| Сущность | Ключевые атрибуты | PK / FK | Кратности |
|---|---|---|---|
| `users` | `id` (UUID, PK, NOT NULL), `email` (VARCHAR, NOT NULL, UNIQUE), `password_hash` (TEXT, NOT NULL), `role` (ENUM: DONOR/NGO/ADMIN/AUDITOR/VOLUNTEER, NOT NULL), `created_at` (TIMESTAMPTZ, NOT NULL) | PK: `id` | 1 пользователь → 0..1 профиль НКО; 1 пользователь → 0..* пожертвований; 1 пользователь → 0..* подписок |
| `ngo_profiles` | `id` (UUID, PK), `user_id` (UUID, FK → users.id, NOT NULL, UNIQUE), `org_name` (VARCHAR, NOT NULL), `inn` (VARCHAR(12), UNIQUE, NOT NULL), `verification_status` (ENUM: PENDING/VERIFIED/REJECTED, NOT NULL), `documents_s3_keys` (JSONB) | PK: `id`, FK: `user_id` | 1 профиль НКО → 1..* кампаний |
| `campaigns` | `id` (UUID, PK), `ngo_id` (UUID, FK → ngo_profiles.id, NOT NULL), `title` (VARCHAR, NOT NULL), `goal_amount` (NUMERIC(14,2), NOT NULL), `collected_amount` (NUMERIC(14,2), NOT NULL DEFAULT 0), `currency` (CHAR(3), NOT NULL DEFAULT 'RUB'), `status` (ENUM: DRAFT/ACTIVE/BLOCKED/CLOSED, NOT NULL), `deadline` (TIMESTAMPTZ) | PK: `id`, FK: `ngo_id` | 1 кампания → 0..* пожертвований; 1 кампания → 0..* отчётов/расходов |
| `donations` | `id` (UUID, PK), `campaign_id` (UUID, FK → campaigns.id, NOT NULL), `donor_id` (UUID, FK → users.id, NOT NULL), `amount` (NUMERIC(14,2), NOT NULL, CHECK > 0), `currency` (CHAR(3), NOT NULL), `type` (ENUM: ONE_TIME/RECURRING, NOT NULL), `status` (ENUM: PENDING/SUCCEEDED/FAILED, NOT NULL), `payment_id` (VARCHAR, UNIQUE), `idempotency_key` (VARCHAR, UNIQUE, NOT NULL), `created_at` (TIMESTAMPTZ, NOT NULL) | PK: `id`, FK: `campaign_id`, `donor_id` | 1 пожертвование → 0..1 подписка (если RECURRING) |
| `recurring_subscriptions` | `id` (UUID, PK), `donation_id` (UUID, FK → donations.id, NOT NULL, UNIQUE), `donor_id` (UUID, FK → users.id, NOT NULL), `campaign_id` (UUID, FK → campaigns.id, NOT NULL), `amount` (NUMERIC(14,2), NOT NULL), `schedule_cron` (VARCHAR, NOT NULL), `next_charge_at` (TIMESTAMPTZ, NOT NULL), `status` (ENUM: ACTIVE/PAUSED/CANCELLED, NOT NULL) | PK: `id`, FK: `donation_id`, `donor_id`, `campaign_id` | 1 подписка → 0..* списаний/пожертвований (по расписанию) |
| `campaign_reports` | `id` (UUID, PK), `campaign_id` (UUID, FK → campaigns.id, NOT NULL), `expense_amount` (NUMERIC(14,2), NOT NULL), `description` (TEXT, NOT NULL), `document_s3_key` (VARCHAR), `published_at` (TIMESTAMPTZ, NOT NULL) | PK: `id`, FK: `campaign_id` | 1 кампания → 0..* отчётов о расходах |

**Пояснения:** связь `users → ngo_profiles` реализована как `1..0..1` (пользователь может быть донором без профиля НКО, но профиль НКО обязательно привязан к пользователю). `campaigns → donations` — `1..0..*` (кампания может не иметь пожертвований, но каждое пожертвование принадлежит ровно одной кампании). Для регулярных взносов `donations → recurring_subscriptions` — `1..0..1`, где подписка ссылается на первичное пожертвование и далее порождает повторные списания.

---

## 5. Применение основных принципов разработки

Сквозной срез UC-02 реализован на TypeScript (Node.js 20, NestJS-совместимая структура, порты и адаптеры). Ниже приведены разборы по каждому принципу; фрагменты кода будут вставлены в соответствующие места.

### 5.1 KISS — «делай проще»

**Где:** `src/domain/Campaign.ts`, метод `assertCanAcceptDonation`.

```
import { Money } from './Money';
import {
  CampaignNotActiveError,
  CampaignExpiredError,
  DonationExceedsGoalError,
} from './errors';

export enum CampaignStatus {
  DRAFT = 'DRAFT',
  ACTIVE = 'ACTIVE',
  BLOCKED = 'BLOCKED',
  CLOSED = 'CLOSED',
}

export class Campaign {
  constructor(
    public readonly id: string,
    public readonly status: CampaignStatus,
    public readonly goalAmount: Money,
    public readonly collectedAmount: Money,
    public readonly deadline?: Date,
  ) {}

  /**
   * FR-02: простая линейная проверка инвариантов кампании
   * без отдельного движка правил (KISS).
   */
  assertCanAcceptDonation(amount: Money): void {
    if (this.status !== CampaignStatus.ACTIVE) {
      throw new CampaignNotActiveError(this.id);
    }
    if (this.deadline && this.deadline.getTime() < Date.now()) {
      throw new CampaignExpiredError(this.id);
    }
    const remaining = this.goalAmount.subtract(this.collectedAmount);
    if (amount.isGreaterThan(remaining)) {
      throw new DonationExceedsGoalError(this.id, remaining.toString());
    }
  }
}
```

**Что даёт:** проверка инвариантов кампании реализована линейно и без избыточного движка правил/конфигураций — достаточно для текущих FR-01/FR-02; код легко читать и покрывать юнит-тестами.

### 5.2 YAGNI — «не понадобится — не делай»

**Где:** `src/domain/Money.ts` и состав поддерживаемых платежей.

```
import { InvalidMoneyError } from './errors';

/**
 * YAGNI: для MVP поддерживаем только RUB (FR-02).
 * Мультивалютность, крипто-платежи и автоматический расчёт
 * налогового вычета сознательно не реализуются, пока нет требования.
 */
export class Money {
  private constructor(
    public readonly amount: number,
    public readonly currency: 'RUB' = 'RUB',
  ) {
    if (!Number.isFinite(amount) || amount <= 0) {
      throw new InvalidMoneyError(amount);
    }
  }

  static rub(amount: number): Money {
    return new Money(amount, 'RUB');
  }

  add(other: Money): Money {
    this.assertSameCurrency(other);
    return new Money(this.amount + other.amount, this.currency);
  }

  subtract(other: Money): Money {
    this.assertSameCurrency(other);
    return new Money(this.amount - other.amount, this.currency);
  }

  isGreaterThan(other: Money): boolean {
    this.assertSameCurrency(other);
    return this.amount > other.amount;
  }

  private assertSameCurrency(other: Money): void {
    if (this.currency !== other.currency) {
      throw new InvalidMoneyError(`Currency mismatch: ${this.currency} vs ${other.currency}`);
    }
  }

  toString(): string {
    return `${this.amount.toFixed(2)} ${this.currency}`;
  }
}
```

**Что даёт:** не тратим бюджет и время на невостребованные фичи (NFR-02, NFR-03), фокус на Must-have FR-02 и минимально достаточной модели денег.

### 5.3 DRY — «не повторяйся»

**Где:** `src/domain/Money.ts` (единая валидация суммы) и `src/api/ApiErrorMapper.ts` (единое преобразование доменных ошибок в HTTP-коды).

```
import {
  AntiFraudRejectedError,
  CampaignExpiredError,
  CampaignNotActiveError,
  CampaignNotFoundError,
  DonationExceedsGoalError,
  InvalidMoneyError,
  PaymentGatewayError,
} from '../domain/errors';

export interface HttpErrorResponse {
  status: number;
  code: string;
  message: string;
}

export class ApiErrorMapper {
  static toHttp(error: unknown): HttpErrorResponse {
    if (error instanceof CampaignNotFoundError) {
      return { status: 404, code: 'CAMPAIGN_NOT_FOUND', message: error.message };
    }
    if (error instanceof CampaignNotActiveError || error instanceof CampaignExpiredError) {
      return { status: 409, code: 'CAMPAIGN_UNAVAILABLE', message: error.message };
    }
    if (error instanceof DonationExceedsGoalError) {
      return { status: 409, code: 'DONATION_EXCEEDS_GOAL', message: error.message };
    }
    if (error instanceof AntiFraudRejectedError) {
      return { status: 422, code: 'ANTI_FRAUD_REJECTED', message: error.message };
    }
    if (error instanceof PaymentGatewayError) {
      return { status: 402, code: 'PAYMENT_FAILED', message: error.message };
    }
    if (error instanceof InvalidMoneyError) {
      return { status: 400, code: 'INVALID_AMOUNT', message: error.message };
    }
    return { status: 500, code: 'INTERNAL_ERROR', message: 'Внутренняя ошибка' };
  }
}
```

**Что даёт:** валидация суммы и маппинг ошибок не дублируются в каждом контроллере/сервисе; при добавлении нового типа ошибки меняется одна точка.

### 5.4 SRP — принцип единственной ответственности

**Где:** разделение на `DonationController` (HTTP), `DonationService` (оркестрация UC), `Campaign`/`Donation` (домен), `AntiFraudService` (правила фрода), `DonationRepository` (БД), `YooKassaAdapter` (внешний шлюз), `BullMqEventPublisher` (очередь).

```
import { Campaign } from '../domain/Campaign';
import { Donation, DonationStatus, DonationType } from '../domain/Donation';
import { Money } from '../domain/Money';
import { CampaignNotFoundError } from '../domain/errors';
import { ICampaignRepository } from './ports/ICampaignRepository';
import { IDonationRepository } from './ports/IDonationRepository';
import { IAntiFraudChecker } from './ports/IAntiFraudChecker';
import { PaymentStrategy } from '../domain/payment/PaymentStrategy';
import { IEventPublisher } from './ports/IEventPublisher';
import { DonationCreatedEvent } from '../domain/events/DonationCreatedEvent';

export interface DonationCommand {
  campaignId: string;
  donorId: string;
  amount: number;
  type: DonationType;
  paymentMethodToken: string;
  idempotencyKey: string;
}

export class DonationService {
  constructor(
    private readonly campaigns: ICampaignRepository,
    private readonly donations: IDonationRepository,
    private readonly antifraud: IAntiFraudChecker,
    private readonly paymentStrategy: PaymentStrategy,
    private readonly events: IEventPublisher,
  ) {}

  async processDonation(cmd: DonationCommand): Promise<Donation> {
    // 1. Защита от повторной обработки (идемпотентность)
    const existing = await this.donations.findByIdempotencyKey(cmd.idempotencyKey);
    if (existing) {
      return existing;
    }

    // 2. Получение кампании и проверка доменных инвариантов
    const campaign: Campaign | null = await this.campaigns.findById(cmd.campaignId);
    if (!campaign) {
      throw new CampaignNotFoundError(cmd.campaignId);
    }

    const amount = Money.rub(cmd.amount);
    campaign.assertCanAcceptDonation(amount);

    // 3. Антифрод-проверка (FR-07)
    await this.antifraud.checkDonation(campaign, amount, cmd.donorId);

    // 4. Оплата через выбранную стратегию (FR-02)
    const paymentResult = await this.paymentStrategy.pay({
      amount,
      currency: amount.currency,
      campaignId: campaign.id,
      donorId: cmd.donorId,
      paymentMethodToken: cmd.paymentMethodToken,
      idempotencyKey: cmd.idempotencyKey,
    });

    // 5. Сохранение пожертвования
    const donation = Donation.create({
      campaignId: campaign.id,
      donorId: cmd.donorId,
      amount,
      type: cmd.type,
      paymentId: paymentResult.paymentId,
      idempotencyKey: cmd.idempotencyKey,
      status: DonationStatus.SUCCEEDED,
    });
    await this.donations.save(donation);
    await this.campaigns.incrementCollectedAmount(campaign.id, amount);

    // 6. Публикация события для Async Worker (FR-05, FR-08)
    await this.events.publish(
      new DonationCreatedEvent(
        donation.id,
        campaign.id,
        cmd.donorId,
        cmd.type,
      ),
    );

    return donation;
  }
}
```

**Что даёт:** каждый класс меняется по одной причине; контроллер не знает о SQL/шлюзе, шлюз не знает о HTTP, домен не зависит от инфраструктуры. Упрощается тестирование и доработка отчётности/антифрода (NFR-03).

### 5.5 OCP — принцип открытости/закрытости

**Где:** `src/domain/antifraud/AntiFraudService.ts` и набор правил `IAntiFraudRule`.

```
import { Campaign } from '../Campaign';
import { Money } from '../Money';
import { AntiFraudRejectedError } from '../errors';
import { IAntiFraudChecker } from '../../application/ports/IAntiFraudChecker';

export interface IAntiFraudRule {
  readonly name: string;
  check(campaign: Campaign, amount: Money, donorId: string): void;
}

export class AntiFraudService implements IAntiFraudChecker {
  constructor(private readonly rules: IAntiFraudRule[]) {}

  async checkDonation(campaign: Campaign, amount: Money, donorId: string): Promise<void> {
    for (const rule of this.rules) {
      rule.check(campaign, amount, donorId);
    }
  }
}

/**
 * Пример правила: блокирует слишком крупные разовые пожертвования.
 * Новые правила добавляются как новые классы IAntiFraudRule
 * без изменения AntiFraudService и DonationService (OCP).
 */
export class LargeAmountRule implements IAntiFraudRule {
  readonly name = 'LARGE_AMOUNT';

  constructor(private readonly threshold: Money) {}

  check(_campaign: Campaign, amount: Money, _donorId: string): void {
    if (amount.isGreaterThan(this.threshold)) {
      throw new AntiFraudRejectedError(
        `Сумма ${amount.toString()} превышает допустимый порог ${this.threshold.toString()}`,
      );
    }
  }
}
```

**Что даёт:** для добавления нового антифрод-правила (FR-07) достаточно добавить новый класс `IAntiFraudRule` и зарегистрировать его в DI-контейнере; `DonationService` и `AntiFraudService` не изменяются.

### 5.6 LSP — принцип подстановки Барбары Лисков

**Где:** `src/domain/payment/PaymentStrategy.ts`, реализации `OneTimePaymentStrategy` и `RecurringPaymentStrategy`.

```
import { Money } from '../Money';
import { PaymentGatewayError } from '../errors';
import { IPaymentGateway, PaymentRequest, PaymentResult } from '../../application/ports/IPaymentGateway';

export interface PaymentStrategy {
  pay(request: Omit<PaymentRequest, 'recurring'>): Promise<PaymentResult>;
}

export class OneTimePaymentStrategy implements PaymentStrategy {
  constructor(private readonly gateway: IPaymentGateway) {}

  async pay(request: Omit<PaymentRequest, 'recurring'>): Promise<PaymentResult> {
    const result = await this.gateway.initiatePayment({ ...request, recurring: false });
    if (!result.paymentId) {
      throw new PaymentGatewayError('Платёжный шлюз не вернул идентификатор платежа');
    }
    return result;
  }
}

export class RecurringPaymentStrategy implements PaymentStrategy {
  constructor(private readonly gateway: IPaymentGateway) {}

  async pay(request: Omit<PaymentRequest, 'recurring'>): Promise<PaymentResult> {
    const result = await this.gateway.initiatePayment({ ...request, recurring: true });
    if (!result.paymentId) {
      throw new PaymentGatewayError('Платёжный шлюз не вернул идентификатор подписки');
    }
    return result;
  }
}
```

**Что даёт:** обе стратегии возвращают одинаковый контракт `PaymentResult` и бросают `PaymentGatewayError` при отказе; `DonationService` может работать с любой из них без проверок `instanceof` и специальных веток.

### 5.7 ISP — принцип разделения интерфейсов

**Где:** `src/application/ports/`.

```
import { Campaign } from '../../domain/Campaign';
import { Donation } from '../../domain/Donation';
import { Money } from '../../domain/Money';
import { DomainEvent } from '../../domain/events/DomainEvent';

// Узкий интерфейс только на чтение — нужен сервисам, которым не надо писать
export interface ICampaignReader {
  findById(id: string): Promise<Campaign | null>;
}

// Полный репозиторий кампаний для сценариев изменения
export interface ICampaignRepository extends ICampaignReader {
  incrementCollectedAmount(campaignId: string, delta: Money): Promise<void>;
}

export interface IDonationRepository {
  save(donation: Donation): Promise<void>;
  findByIdempotencyKey(key: string): Promise<Donation | null>;
}

export interface IPaymentGateway {
  initiatePayment(request: PaymentRequest): Promise<PaymentResult>;
}

export interface PaymentRequest {
  amount: Money;
  currency: string;
  campaignId: string;
  donorId: string;
  paymentMethodToken: string;
  idempotencyKey: string;
  recurring: boolean;
}

export interface PaymentResult {
  paymentId: string;
  status: 'SUCCEEDED' | 'PENDING' | 'FAILED';
}

export interface IEventPublisher {
  publish(event: DomainEvent): Promise<void>;
}

export interface IAntiFraudChecker {
  checkDonation(campaign: Campaign, amount: Money, donorId: string): Promise<void>;
}
```

**Что даёт:** `AntiFraudService`/отчётные сервисы могут зависеть только от `ICampaignReader`, а не тащить методы записи; уменьшается связность и упрощаются моки в тестах.

### 5.8 DIP — принцип инверсии зависимостей

**Где:** `src/application/DonationService.ts` (зависит от интерфейсов) и `src/container.ts` (внедрение конкретных адаптеров).

```
import { DonationService } from './application/DonationService';
import { AntiFraudService, LargeAmountRule } from './domain/antifraud/AntiFraudService';
import { OneTimePaymentStrategy, RecurringPaymentStrategy } from './domain/payment/PaymentStrategy';
import { Money } from './domain/Money';
import { DonationType } from './domain/Donation';

// Конкретные адаптеры (infrastructure)
import { TypeOrmCampaignRepository } from './infrastructure/repositories/TypeOrmCampaignRepository';
import { TypeOrmDonationRepository } from './infrastructure/repositories/TypeOrmDonationRepository';
import { YooKassaAdapter } from './infrastructure/payment/YooKassaAdapter';
import { BullMqEventPublisher } from './infrastructure/queue/BullMqEventPublisher';
import { DataSource } from 'typeorm';
import { Queue } from 'bullmq';
import { HttpClient } from './infrastructure/http/HttpClient';

export interface AppConfig {
  yooKassaBaseUrl: string;
  yooKassaSecretKey: string;
  largeAmountThresholdRub: number;
}

/**
 * Точка сборки (composition root).
 * Бизнес-логика зависит только от интерфейсов,
 * конкретные реализации подставляются здесь (DIP).
 */
export function buildContainer(
  dataSource: DataSource,
  queue: Queue,
  httpClient: HttpClient,
  config: AppConfig,
) {
  const campaignRepo = new TypeOrmCampaignRepository(dataSource);
  const donationRepo = new TypeOrmDonationRepository(dataSource);
  const gateway = new YooKassaAdapter(
    httpClient,
    config.yooKassaBaseUrl,
    config.yooKassaSecretKey,
  );
  const antifraud = new AntiFraudService([
    new LargeAmountRule(Money.rub(config.largeAmountThresholdRub)),
  ]);
  const events = new BullMqEventPublisher(queue);

  const oneTimeStrategy = new OneTimePaymentStrategy(gateway);
  const recurringStrategy = new RecurringPaymentStrategy(gateway);

  // Фабрика выбора стратегии по типу пожертвования
  const resolveStrategy = (type: DonationType) =>
    type === DonationType.RECURRING ? recurringStrategy : oneTimeStrategy;

  return {
    campaignRepo,
    donationRepo,
    antifraud,
    events,
    resolveStrategy,
    createDonationService(type: DonationType): DonationService {
      return new DonationService(
        campaignRepo,
        donationRepo,
        antifraud,
        resolveStrategy(type),
        events,
      );
    },
  };
}
```

**Что даёт:** бизнес-логика (`DonationService`, домен) не зависит от конкретных ORM, очереди и платёжного провайдера; реализации можно заменить (например, на in-memory репозитории для тестов или другого платёжного провайдера) без изменения доменного и прикладного кода (NFR-02, NFR-03).
