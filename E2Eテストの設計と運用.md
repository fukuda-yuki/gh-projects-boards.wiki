# AIと人間が保守できるE2Eテストの設計と運用

> \*\*このページの位置づけ\*\*：プロジェクトに取り込むための標準案・教育記事です。既存プロジェクトの採用済み規約を記録したものではありません。具体例は \*\*TypeScript + Playwright Test\*\* を使います。製品本体の実装言語は問いませんが、既存E2Eが.NETなど別のテストランナーの場合、FixtureのAPIやライフサイクルはそのまま置き換えられません。
>
> サンプルリポジトリのクローンやソースコードの閲覧は不要です。用語、判断理由、実装のつながり、運用上の注意をこのページにまとめています。リンクは出典確認用であり、学習の前提ではありません。

## このページで学ぶこと

E2Eテストは、ブラウザーを操作するコードの集まりではありません。利用者にとって重要な振る舞いを継続して確認し、失敗したときに理由を説明できる仕組みです。本記事では、次の順にその仕組みを組み立てます。

1. [設計思想と実装上の選択を分ける](#1-設計思想と実装上の選択を分ける)
2. [検証する振る舞いを決める](#2-検証する振る舞いを決める)
3. [Spec・Page Object・App・Fixtureの責務を分ける](#3-specpage-objectappfixtureの責務を分ける)
4. [Fixtureと実行スコープを理解する](#4-fixtureと実行スコープを理解する)
5. [一つのテストを構成要素から組み立てる](#5-一つのテストを構成要素から組み立てる)
6. [ロケーターと待機を設計する](#6-ロケーターと待機を設計する)
7. [認証と複数ユーザーを扱う](#7-認証と複数ユーザーを扱う)
8. [テストデータを自分で用意し自分で片付ける](#8-テストデータを自分で用意し自分で片付ける)
9. [実行対象と品質ゲートを設計する](#9-実行対象と品質ゲートを設計する)
10. [失敗したテストを正しく直す](#10-失敗したテストを正しく直す)
11. [AIをテスト実装と保守の協力者にする](#11-aiをテスト実装と保守の協力者にする)
12. [既存プロジェクトへ段階的に取り込む](#12-既存プロジェクトへの取り込み方)
13. [理解を確かめる小さな演習](#13-理解を確かめる小さな演習)

\---

## 1\. 設計思想と実装上の選択を分ける

### 1.1 目的はテストを短くすることではない

画面の構造、ログイン手順、データ作成、業務上の期待結果を一つのSpecに書くと、どの変更がどこに影響するのか分かりにくくなります。AIにコードを増やしてもらう場合も、この混在は解消されません。むしろ、同じ不安定な書き方が多くのテストに広がるおそれがあります。

目指すのは、**テストを書く人が「どの条件で、何をして、何を確かめるか」に集中でき、失敗時には準備・操作・期待結果のどこが崩れたかを追える状態**です。コードの短さは、その設計から得られる結果であって、最優先の目標ではありません。

例えば「提出済みになることを確認する」という検証は、ボタンのCSSクラスが変わっても変わりません。一方、提出後の状態を「審査待ち」にする仕様変更では、期待結果を見直す必要があります。この二つを同じ種類の修正として扱わないことが、責務を分ける理由です。

### 1.2 四つの層で考える

|層|内容|この標準案での扱い|
|-|-|-|
|設計原則|利用者の振る舞いを検証する、テストを独立させる、責務と後始末の責任を明確にする|採用の中心。実装方法が変わっても維持する|
|チームの規約|Specのimport元、命名、検証の配置、例外の記録方法|チームで決め、一貫させる|
|実装パターン|POM、Appファサード、Fixture、認証状態の再利用、データ生成|解決する問題があるときに選ぶ|
|環境・運用の選択|Docker、特定のパッケージ管理ツール、Skillsの数、実行回数、CIの製品|原則と切り離す。環境に合わせる|

Playwrightの公式資料も、利用者から見える振る舞い、独立したテスト、変化に強いロケーターを重視しています。ただし、Appというクラス名や特定のディレクトリ構成を必須にしているわけではありません。[公式：Best Practices](https://playwright.dev/docs/best-practices)

### 1.3 採用するものと、無条件には採用しないもの

本標準案の基本は、POMとFixtureによる責務分離、必要に応じた薄いApp、テストごとの状態分離、結果に基づく失敗調査です。

一方、共有の「現在のPage」を切り替えるストア、worker単位で共有するPage、深い継承階層、すべてのFixtureの自動実行、固定個数のSkillsは、最初から導入しません。必要性が確認できたものだけを追加します。**既存のシンプルな構成を壊して、テンプレートの外形に合わせることは目的ではありません。**

夜間auto-heal、失敗を契機とした無人の修正PR生成、自動承認・自動マージは本標準案の対象外です。通常のCIでテストを実行し、失敗情報を保存することと、自律的にコードを修正することは別の運用です。

## 2\. 検証する振る舞いを決める

### 2.1 コードより先に三つの文を書く

新しいテストでは、まず前提・操作・期待結果を記述します。

> \*\*前提\*\*：利用者が、自分の下書き申請を開いている。  
> \*\*操作\*\*：「申請する」を押す。  
> \*\*期待結果\*\*：その申請が「申請済み」と表示される。

「ボタンを押せた」「ページが開いた」だけでは、申請が成立したとは限りません。期待結果は、受け入れ条件や承認された仕様から決めます。実際の画面がそうなっているという理由だけで、期待結果を追従させてはいけません。

また、この例の焦点が「提出」であれば、下書きの作成は準備です。準備にAPIを使うことはできます。しかし、「画面から下書きを作成できること」を検証するテストで、その作成自体をAPIに置き換えると、確認したかった振る舞いがなくなります。

### 2.2 どこまでをE2Eで確認するか

本標準案では、重要な利用者の導線、権限をまたぐ業務、画面とサーバーの連携をE2Eの主対象とします。大量の入力値の組み合わせや計算式の網羅は、より狭い範囲のテストで確認できないかを先に検討します。

第三者サービスを置き換える場合は、「外部連携そのものまで確認した」とは扱いません。実サーバーを含む回帰テストと、通信を置き換えた画面テストでは、保証する境界が異なります。境界をテスト名や説明に残します。

### 2.3 一つの振る舞いに、必要な数の検証を書く

一つのテストにassertionが一つしかあってはいけない、という規則は設けません。「対象の申請を開いた」「提出後に状態が変わった」という関連した確認は同居できます。避けるのは、登録・編集・検索・承認・削除という独立した業務を、失敗箇所の分からない一本の長いテストに詰め込むことです。

## 3\. Spec・Page Object・App・Fixtureの責務を分ける

### 3.1 それぞれが答える問い

|構成要素|答える問い|主な責務|持たせないもの|
|-|-|-|-|
|Spec|何ができることを確かめるのか|前提、業務操作の順序、期待結果|画面構造の詳細、資源管理の重複|
|Page Object|この画面をどう操作・観測するか|ロケーター、意味のある操作、画面遷移|テスト全体のシナリオ、隠れた業務判定|
|Component Object|この部品をどう操作するか|ダイアログ、表、ナビゲーションなどの共通操作|無関係な画面全体の制御|
|App|どの画面の操作を使うか|Page Objectへの分かりやすい入口|全業務を実行する巨大なクラス|
|Fixture|誰が準備し、いつ渡し、いつ片付けるか|依存関係、生成、提供、後始末|本来Specに見えるべき主要な業務操作|
|データ生成・API補助|どのデータをどう準備するか|入力値の生成、テスト用資源の作成・削除|UI検証の代替、無関係な共有データの変更|

POMは画面の詳細を一か所に集め、テストから再利用する方法です。Fixtureは、そのオブジェクトをテストに渡すための別の仕組みです。両者を組み合わせることで、Specから生成や後始末の重複を減らせます。[公式：Page object models](https://playwright.dev/docs/pom) [公式：Fixtures](https://playwright.dev/docs/test-fixtures)

### 3.2 Page Objectを単なるクリック集にしない

`clickBlueButton()`ではなく`submit()`のように、利用者の操作の意味を表す名前にします。ただし、`completeEverything()`のように複数の業務を隠す名前も避けます。入力・送信のまとまりは操作メソッドにできますが、どの期待結果を確認したかはSpecから読み取れる状態にします。

本標準案では、業務上の合否判定はSpec、または明示的に呼び出す検証専用ヘルパーに置きます。Page Objectは観測対象のLocatorを公開できます。操作メソッドが内部で勝手にassertionを増やす構成は基本にしません。

これは**本標準案の責務分離の規約**です。PlaywrightがPage Object内の`expect`を禁止しているわけではありません。公式POM例には内部で検証する例もあります。共通の検証ヘルパーを設けるときは、呼び出し名と失敗メッセージから検証内容が分かるようにします。[公式：Page object models](https://playwright.dev/docs/pom)

### 3.3 Appは薄い入口にする

`app.application`から申請画面を扱えるようにすると、テストを書く人は多くのクラス名や生成方法を覚えずに済みます。これがAppの役割です。

画面が少なければ、`applicationPage`を直接Fixtureで提供しても構いません。画面が増えて入口の統一が役立つ段階でAppを置きます。URL階層と同じ形のメソッドチェーンや、Page Objectの継承用基底クラスは必須ではありません。

一つの`Page`に結び付いたAppであれば、Page Objectを保持する単純な構成で十分です。後述する複数ユーザーのケースでも、まずはユーザーごとに別のAppを持つ方法を考えます。

## 4\. Fixtureと実行スコープを理解する

### 4.1 Fixtureは「値」だけでなく「寿命」を渡す

Fixtureとは、テストの依存対象を準備して渡す仕組みです。依存性注入、つまり**使う側ではなく外側が必要なオブジェクトを用意する設計**として捉えられます。

```ts
// 説明用の形。resourceの具体的な実装は後の教材例で示す。
resource: async ({ dependency }, use) => {
  const value = await prepare(dependency);
  try {
    await use(value); // テストや依存先Fixtureに値を渡す。
  } finally {
    await cleanup(value); // 利用が終わってから後始末する。
  }
}
```

`use`は単に値を返す関数ではありません。`await use(value)`の前後が、そのFixtureの準備と後始末の境界になります。依存されるFixtureは先に準備され、依存する側の利用が終わってから片付けられます。通常のFixtureは必要になったときに準備されます。`auto: true`は明示要求がなくても実行する指定です。[公式：Fixtures](https://playwright.dev/docs/test-fixtures)

本標準案では、すべてのテストに必要な診断処理などを除き、自動Fixtureを増やしません。認証不要のテストにまでブラウザーやログイン準備が発生する構成は避けます。

### 4.2 test・worker・実行全体を混同しない

|範囲|典型例|注意点|
|-|-|-|
|test単位|組み込みの`page`・`context`・`request`、それに依存するAppやテストデータ|通常はテストごとの寿命で使う|
|worker単位|組み込みの`browser`、独自のworker用アカウント割り当て|workerごとに別物。失敗によるworker再起動でも作り直される|
|ファイル・describeのフック|`beforeAll`・`afterAll`|実行されるファイルやグループとworkerの組み合わせに関係する。「全テストで一回」ではない|
|一回のテスト起動に関係する準備|setup project、`globalSetup`|複数CIジョブ・shard・別プロセスをまたぐ「世界に一回」は保証しない|

長く生存するworker Fixtureは、短い寿命のtest Fixtureに依存できません。例えばworker Fixtureで組み込みの`page`を受け取るのではなく、必要な場合はworker単位で独立した資源を生成し、その所有者が片付けます。[公式：Fixtures](https://playwright.dev/docs/test-fixtures)

並列workerは別プロセスです。したがって、モジュール変数がすべてのworkerで共有されるわけではありません。しかし、同一worker内の状態持ち越しや、一つのテスト中で複数の役割が同じ変数を書き換える問題は残ります。[公式：Parallelism](https://playwright.dev/docs/test-parallel) [公式：Retries](https://playwright.dev/docs/test-retries)

### 4.3 beforeAllで何が問題になるのか

通常のUI準備は`beforeEach`またはtest単位のFixtureに置きます。**組み込みの`page`・`context`、およびそれらに依存するAppを、`beforeAll`で各テスト用のものとして使うことはできません。** `browser`から自分でContextやPageを作る方法はありますが、それはテスト間で状態を共有する別の設計です。

また、worker用Pageでログインしても、各テストの別Contextまでログイン済みにはなりません。認証状態を再利用するなら、状態を保存し、それを各Contextの初期状態として読み込ませます。

重要な例外として、**`request`まで一律に「beforeAllで使用不可」と説明するのは正確ではありません。** Playwright公式には、`beforeAll(async ({ request }) => ...)`と`afterAll`でAPIを呼ぶ例があります。フック内で提供された`request`を変数に保持して後続テストで再利用する設計とは区別してください。チームが独自に禁止することはできますが、その場合は「プロジェクト規約」と明記します。[公式：API testing](https://playwright.dev/docs/api-testing) [公式：test.beforeAll](https://playwright.dev/docs/api/class-test#test-before-all)

### 4.4 どこに準備を書くかの判断

個々のテストに固有のデータや画面操作はtest単位にします。認証状態を先に生成して依存テストに使わせたい場合はsetup projectを候補にします。レポートや通常のFixtureを使った準備を記述できるためです。[公式：Global setup and teardown](https://playwright.dev/docs/test-global-setup-teardown)

高価な準備をworker単位にするのは、分離条件が説明できる場合に限ります。「遅いからPageを共有する」より、APIによる準備や認証状態の再利用でUI操作を減らせないかを先に検討します。

`beforeAll`もworker Fixtureも、失敗後の再実行などで再び走り得ます。同じ準備が複数回走っても安全か、生成物が衝突しないか、失敗途中から回復できるかを考える必要があります。

## 5\. 一つのテストを構成要素から組み立てる

### 5.1 教材アプリの契約

以下は、このページのために作成した**架空の申請アプリ向けの教育用コード**です。対象アプリは同梱していません。URL、画面文言、APIは実プロジェクトの事実ではなく、次の契約を仮定しています。

|対象|教材上の契約|
|-|-|
|`POST /api/test/applications`|`{ title, status: 'draft' }`で下書きを作成し、HTTP 201と`{ id, title }`を返す|
|`DELETE /api/test/applications/:id`|自分が作成した申請を削除する。削除済みなら404、削除成功なら204を返す|
|`/applications/:id`|申請の詳細画面。レベル1の見出しはタイトルと一致する|
|「申請する」ボタン|提出操作を実行する|
|`data-testid="application-status"`|申請の状態を表示し、提出成功後は「申請済み」になる|

教材では認証を省略しています。実環境では、承認済みの認証方法とテスト専用APIのアクセス制御が必要です。上のAPIを製品に無条件で追加したり、本番環境で実行したりしてはいけません。

想定配置は次のとおりです。**配置名は説明用であり、既存プロジェクトをこの形へ全面移行する指示ではありません。**

```text
playwright.config.ts
tsconfig.e2e.json
e2e/
  app.ts
  pages/application-page.ts
  data/application-api.ts
  fixtures/test.ts
  tests/submit-application.spec.ts
```

### 5.2 画面の操作と観測対象をまとめる

`e2e/pages/application-page.ts`

```ts
import type { Locator, Page } from '@playwright/test';

export class ApplicationPage {
  constructor(private readonly page: Page) {}

  get heading(): Locator {
    return this.page.getByRole('heading', { level: 1 });
  }

  get status(): Locator {
    return this.page.getByTestId('application-status');
  }

  async open(id: string): Promise<void> {
    await this.page.goto(`/applications/${encodeURIComponent(id)}`);
  }

  async submit(): Promise<void> {
    await this.page.getByRole('button', {
      name: '申請する',
      exact: true,
    }).click();
  }
}
```

画面に固有のロケーターはここに閉じ込めます。`submit()`は操作を表し、提出成功の合否判定は持ちません。`status`はLocatorなので、SpecでPlaywrightの再試行付きassertionを使えます。

### 5.3 画面への入口をAppに置く

`e2e/app.ts`

```ts
import type { Page } from '@playwright/test';
import { ApplicationPage } from './pages/application-page';

export class App {
  readonly application: ApplicationPage;

  constructor(page: Page) {
    this.application = new ApplicationPage(page);
  }
}
```

このAppは一つのPageに結び付いています。「現在のPage」を指すグローバル変数も、遅延生成の仕組みも不要です。新しい画面が必要になったら、既存の粒度に合わせて入口を追加します。

### 5.4 準備用APIを型のある小さなクライアントにする

`e2e/data/application-api.ts`

```ts
import type { APIRequestContext } from '@playwright/test';

export type DraftApplication = {
  id: string;
  title: string;
};

function parseDraft(value: unknown): DraftApplication {
  if (
    typeof value !== 'object' || value === null ||
    !('id' in value) || typeof value.id !== 'string' ||
    !('title' in value) || typeof value.title !== 'string' ||
    value.id.length === 0
  ) {
    // 応答本文を丸ごと例外に含めない。
    throw new Error('下書き作成APIの応答形式が契約と異なります');
  }
  return { id: value.id, title: value.title };
}

export class ApplicationApi {
  constructor(private readonly api: APIRequestContext) {}

  async createDraft(title: string): Promise<DraftApplication> {
    const response = await this.api.post('/api/test/applications', {
      data: { title, status: 'draft' },
    });
    if (response.status() !== 201) {
      throw new Error(`下書きの準備に失敗: HTTP ${response.status()}`);
    }
    const body: unknown = await response.json();
    return parseDraft(body);
  }

  async remove(id: string): Promise<void> {
    const response = await this.api.delete(
      `/api/test/applications/${encodeURIComponent(id)}`,
    );
    // すでに削除済みでも、後始末の目的は達成している。
    if (response.status() !== 204 \&\& response.status() !== 404) {
      throw new Error(`申請の後始末に失敗: HTTP ${response.status()}`);
    }
  }
}
```

ここでのHTTPステータスや応答形式の確認は、準備処理の契約を守るためのものです。画面で提出できたかという業務上の合否判定とは別です。準備に失敗した状態でテストを続けると、無関係な画面エラーに見えてしまうため、原因の分かる位置で失敗させます。

### 5.5 生成と後始末をFixtureに持たせる

`e2e/fixtures/test.ts`

```ts
import { randomUUID } from 'node:crypto';
import { test as base } from '@playwright/test';
import { App } from '../app';
import {
  ApplicationApi,
  type DraftApplication,
} from '../data/application-api';

type Fixtures = {
  app: App;
  draftApplication: DraftApplication;
};

export const test = base.extend<Fixtures>({
  app: async ({ page }, use) => {
    await use(new App(page));
    // page/context自体の後始末は組み込みFixtureが担当する。
  },

  draftApplication: async ({ context }, use) => {
    // ブラウザーとCookieを共有するAPIクライアントを使う。
    const api = new ApplicationApi(context.request);
    const draft = await api.createDraft(`経費申請-e2e-${randomUUID()}`);
    try {
      await use(draft);
    } finally {
      await api.remove(draft.id);
    }
  },
});

export { expect } from '@playwright/test';
```

`draftApplication`を使うテストだけが下書きを作ります。UUIDは他の実行との名前の衝突を避けるために使い、期待結果をランダムにするためには使いません。

`context.request`はそのBrowserContextとCookieを共有します。一方、組み込みの`request` Fixtureは独立したAPIRequestContextです。名前が似ていても、ブラウザーでログインした結果が両方に反映されるとは限りません。[公式：APIRequestContext](https://playwright.dev/docs/api/class-apirequestcontext)

`finally`で後始末を試みますが、OSによる強制終了や通信断まで解決できるわけではありません。サーバーで作成済みなのに応答を受け取れなかった場合もIDが分からず残存し得ます。実際の共有環境では、テスト実行IDによる所有者追跡、期限付きデータ、承認済みの残存データ回収などを組み合わせます。後始末の失敗を空の`catch`で捨てないことも必要です。

### 5.6 Specには意図を残す

`e2e/tests/submit-application.spec.ts`

```ts
import { test, expect } from '../fixtures/test';

test('下書きを提出すると申請済みになる', {
  tag: '@smoke',
}, async ({ app, draftApplication }) => {
  await app.application.open(draftApplication.id);
  await expect(app.application.heading).toHaveText(draftApplication.title);

  await app.application.submit();

  await expect(app.application.status).toHaveText('申請済み');
});
```

このSpecを読むだけで、何を用意し、何を操作し、何を確認するかが分かります。クラスの生成、APIへのアクセス、申請の削除、画面構造の詳細は持っていません。

ボタンの構造だけが変わればPage Objectを直します。準備APIの仕様が変わればAPIクライアントを直します。業務上の期待結果が変わるなら、承認された仕様変更を確認してSpecを直します。**修正場所を決める軸はファイル名ではなく、変わった責務です。**

### 5.7 最小の実行設定

`playwright.config.ts`

```ts
import { defineConfig, devices } from '@playwright/test';

const baseURL = process.env.E2E\_BASE\_URL;
if (!baseURL) {
  throw new Error('E2E\_BASE\_URLに承認済みテスト環境のURLを指定してください');
}

export default defineConfig({
  testDir: './e2e/tests',
  fullyParallel: true,
  forbidOnly: Boolean(process.env.CI),
  retries: 0,
  reporter: \[\['list'], \['html', { open: 'never' }]],
  use: {
    baseURL,
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
  },
  projects: \[{
    name: 'chromium',
    use: { ...devices\['Desktop Chrome'] },
  }],
});
```

この例は起動済みのテスト対象に接続します。アプリ起動をPlaywrightに管理させる場合は、実際の起動コマンドに合わせて`webServer`を別途設計します。コンテナー実行は前提にしません。

`retries: 0`は教材で失敗を観察しやすくするための選択です。チームのCIで別の再試行回数を採用することは禁止しません。`trace: 'retain-on-failure'`も教材上の選択で、保存容量や機密性を評価して運用値を決めます。

TypeScriptの型検査設定の例は次のとおりです。

`tsconfig.e2e.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noEmit": true,
    "types": \["node"]
  },
  "include": \["e2e/\*\*/\*.ts", "playwright.config.ts"]
}
```

以下は、この教材用に定義する`package.json`のscripts抜粋です。既存のscriptsがある場合は、その名前と対象範囲を確認して使います。Playwright Test、TypeScript、Node.jsの型定義が、承認済みの互換バージョンで導入されていることを前提とします。

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "typecheck:e2e": "tsc --noEmit -p tsconfig.e2e.json"
  }
}
```

PowerShellでの実行例です。指定先に教材の契約を実装したアプリが起動している必要があります。

```powershell
$env:E2E\_BASE\_URL = "http://127.0.0.1:3000"
npm run typecheck:e2e
npm run test:e2e -- --list
npm run test:e2e -- e2e/tests/submit-application.spec.ts --project=chromium --retries=0
```

各コマンドの終了結果を確認してから次へ進みます。対象ファイルが一覧にない、0件しか実行されない、別の環境へ接続している場合を「成功」とは扱いません。Playwrightのテスト実行は型検査の代わりにならないため、型検査は別に行います。[公式：TypeScript](https://playwright.dev/docs/test-typescript) [公式：Command line](https://playwright.dev/docs/test-cli)

## 6\. ロケーターと待機を設計する

### 6.1 ロケーターは画面との契約である

ロケーターは、操作対象を特定するための記述です。見た目の都合で付いたCSSクラスや要素の順番だけに依存すると、業務上の振る舞いが変わっていなくてもテストが壊れます。基本は役割と名前、ラベルなど、利用者が対象を識別する情報です。表示上の情報だけで安定して識別できないものには、明示的なテストIDを使います。[公式：Locators](https://playwright.dev/docs/locators)

|状況|基本の選択|
|-|-|
|「保存」ボタン|`getByRole('button', { name: '保存', exact: true })`|
|「メールアドレス」入力欄|`getByLabel('メールアドレス', { exact: true })`|
|特定のダイアログ内の保存|ダイアログを識別してから、その内部のボタンを検索する|
|同じ文言が繰り返される行|申請番号など対象を一意にする情報で行を絞り込む|
|安定した意味上の識別子が必要な状態表示|開発側と契約した`data-testid`|

例えば次は「先に見つかった保存ボタン」ではなく、「申請の編集ダイアログ内の保存ボタン」を表します。

```ts
const dialog = page.getByRole('dialog', { name: '申請の編集', exact: true });
await dialog.getByRole('button', { name: '保存', exact: true }).click();
```

複数候補に一致したとき、`first()`や`nth()`を付けて消すだけでは、別の対象を操作して通るテストになるおそれがあります。`exact: true`も万能ではなく、同じ名前の要素が二つある場合は親領域や対象データで絞る必要があります。

CSS/XPathや`nth()`は、Playwrightで使用できないAPIではありません。本標準案では、意味のあるロケーターを優先し、構造依存の選択は理由と代替不能性を説明する例外にします。順位そのものが仕様であるランキングの検証など、順序が検証対象の場合は、その前提を明示して順序を扱えます。

### 6.2 操作可能になることと、業務が完了することは違う

Playwrightはクリック等の操作時に、その操作に必要な可視性や有効性などを確認します。そのため、すべてのクリックの前に同じ可視性待機を重ねる必要はありません。ただし、クリック後の非同期処理が業務的に完了することまでは、一般にクリックだけで保証できません。[公式：Auto-waiting](https://playwright.dev/docs/actionability)

```ts
// 避ける：時間が経ったことだけを根拠にする。
await page.waitForTimeout(3000);

// 避ける：一度だけ取得したbooleanを検証する。
expect(await app.application.status.isVisible()).toBe(true);

// 基本：期待する状態になるまで再試行するassertionを使う。
await expect(app.application.status).toHaveText('申請済み');
```

固定待機は「なぜ待っているか」を表しません。短ければ失敗し、長ければ無駄になります。期待する文言、URL、対象行、ダウンロードなど、必要な条件を待ちます。URLだけ変わっても保存に成功したとは限らないため、業務の完了条件と対応させます。[公式：Assertions](https://playwright.dev/docs/test-assertions)

非表示になるローディング表示、ポップアップやダウンロードなどには明示的な待機が必要になることがあります。イベントは操作より先に待ち受けを登録して、発火を取り逃がさないようにします。「明示待機は全部禁止」ではなく、「必要な同期条件を表しているか」で判断します。

### 6.3 安易な修正で失敗を隠さない

`force: true`、全体タイムアウトの延長、再試行の増加、直列化は、根拠なしに使うと本当の不具合を見えにくくします。例えばオーバーレイに覆われて押せないボタンを強制クリックすると、実利用者には操作できない問題を無視することになります。

待機時間の見直しが必要な正当なケースもあります。その場合は、何の処理が通常どの条件で長くなるか、どの完了条件を待つか、変更範囲と上限は何かを示し、局所的に変更します。

## 7\. 認証と複数ユーザーを扱う

### 7.1 テストの目的から認証方式を選ぶ

|方式|適した目的|必ず確認すること|
|-|-|-|
|ログイン画面を操作する|ログイン成功・失敗、入力エラー、ログアウトなど認証UI自体の検証|各ケースが独立していること。共有セッションを無効化しないこと|
|`storageState`を読み込む|認証後の機能の検証|保存の完了、期限、アカウントの共有条件、ファイルの機密性|
|APIで認証する|ログインUIが検証対象ではなく、承認済みの認証APIがある|認証方式が本当に対応していること。ブラウザーへ正しく状態が反映されること|
|ユーザー別のContext/Appを使う|申請者と承認者など、複数の役割が関わる業務|各操作の実行者、Contextの分離、追加資源の後始末|

`storageState`はCookieやlocalStorageなどの認証関連状態を再利用する仕組みです。IndexedDBが必要な認証では対応オプションと導入バージョンを確認します。sessionStorageやサーバー側のデータまで丸ごと保存するものではありません。[公式：Authentication](https://playwright.dev/docs/auth)

認証状態をsetup projectで生成する場合は、ログイン完了を確認してから保存し、実テストのprojectにそのsetupへの依存関係を設定します。「保存ファイルが存在する」だけでは、有効な状態である証拠にはなりません。

### 7.2 状態ファイルの共有と、アカウントの共有を区別する

同じ状態ファイルから別のBrowserContextを作れば、ブラウザー上の操作状態は分けられます。しかし、アカウント設定、同じユーザーのカート、同じサーバー側セッションなどは共有され得ます。別Contextだから業務データも独立している、とは考えません。

参照専用なら同じアカウントを使える場合があります。データを更新するテストでは、テストごとのデータ分離、workerごとのアカウント、テストごとのアカウントのどれが必要かを検討します。ログアウトやパスワード変更のようにセッションそのものを壊すテストは、共有認証から切り離します。[公式：Authentication](https://playwright.dev/docs/auth)

### 7.3 Cookieを自分で解析し直さない

Cookieベースの認証APIであれば、そのContextの`request`を使うことで、API応答のCookieをブラウザーと共有できます。[公式：APIRequestContext](https://playwright.dev/docs/api/class-apirequestcontext)

以下は、その方式の**補助関数の例**です。`/api/auth/session`は教材上の仮定であり、実プロジェクトに存在するとは限りません。

```ts
import type { BrowserContext } from '@playwright/test';

type Credentials = { username: string; password: string };

export async function loginWithCookieApi(
  context: BrowserContext,
  credentials: Credentials,
): Promise<void> {
  const response = await context.request.post('/api/auth/session', {
    data: credentials,
  });
  if (!response.ok()) {
    throw new Error(`認証APIに失敗: HTTP ${response.status()}`);
  }
}
```

この関数だけで任意のSSOやBearerトークン方式へ対応できるわけではありません。認証後は、権限のある画面や利用者情報などで有効性を確認します。`Set-Cookie`を文字列分割して再構築すると、属性の意味を落とすおそれがあるため、Playwrightの機構を優先します。

### 7.4 複数の実行者を明示する

複数ユーザーの業務では、「現在のユーザー」を暗黙に切り替えるより、まず`applicant`と`approver`のように別々のAppを提供する設計を考えます。両者は、別の認証状態を持つBrowserContextとPageに結び付けます。

この場合のFixtureは、必要なContextを作成し、PageとAppを生成し、テストに渡した後に作成したContextを閉じます。`browser.newContext()`で追加した資源は、組み込みのテスト用Contextとは別に所有者を決める必要があります。

追加Contextに必要な`baseURL`、言語、タイムゾーン、端末設定、権限、HTTPヘッダーなども明示的に引き継ぎます。projectの`use`が手動生成Contextへすべて自動適用されると仮定しないでください。複数資源の途中生成に失敗した場合も、すでに作った資源を片付けます。

既存基盤に`switchUser`がある場合、それを否定して全面移行する必要はありません。ただし、切り替え前に作成したPage ObjectやLocatorは古いPageに結び付いたままになり得ます。古いオブジェクトの保持、組み込み`page`との食い違い、切り替え先への設定継承、後始末の契約を確認します。

## 8\. テストデータを自分で用意し自分で片付ける

### 8.1 Factoryは単なる乱数生成器ではない

データ生成関数には、正常な基本値を用意し、今回のテストに必要な差分だけを指定できる役割があります。データ生成とサーバーへの登録は分けると理解しやすくなります。

```ts
type ApplicationInput = {
  title: string;
  amount: number;
  currency: 'JPY';
};

export function buildApplicationInput(
  overrides: Partial<ApplicationInput> = {},
): ApplicationInput {
  return {
    title: '交通費申請',
    amount: 1200,
    currency: 'JPY',
    ...overrides,
  };
}
```

これは値を作るだけの関数です。登録と削除はAPI補助やFixtureが担当します。既存データの「一番上の行」を使う方法と違い、どの条件で作られたものを検証しているかが分かります。

乱数は衝突回避に限定するのを基本とします。ランダム入力そのものを検証する場合は、再現可能なseedや入力記録が必要です。通常の回帰テストで期待結果まで不必要に変動させません。

### 8.2 分離には二つの面がある

ブラウザーの分離とサーバーデータの分離は別です。テストごとにContextを作っても、同じレコードを二つのテストが更新すれば競合します。

作成した資源のIDを保持し、そのテストが所有するものだけを削除します。「テストデータらしい名前を全部削除」「全件削除して初期化」は、他の実行と共存する環境では使いません。実行ID、CIジョブ、shard、アカウントなどが異なる場合の衝突も考慮します。

資源の所有関係がある場合は、依存関係の逆順に片付けます。申請に添付ファイルを作ったなら、削除APIの契約に従い、添付と申請の両方が残らないかを確認します。

### 8.3 準備の共通化で前提を隠しすぎない

すべてを`readyToTest`のような巨大Fixtureに集めると、何が準備されたか分からなくなります。`draftApplication`や`applicationWithAttachment`のように前提を表す名前を使い、シナリオによって変わる条件は引数や専用Fixtureで明示します。

再利用がまだない小さな準備まで、抽象Factoryや汎用Builderにする必要はありません。必要な前提と所有資源が読み取れる最小の構成を選びます。

## 9\. 実行対象と品質ゲートを設計する

### 9.1 タグは実行上の意味を持たせる

`@smoke`は重要導線を選ぶためのタグ、機能タグは領域別に選ぶためのタグなど、選択理由を先に決めます。速いテストを無条件にすべてsmokeにすることも、失敗するテストを通常実行から消すためにタグを付け替えることも避けます。

Playwrightではタグを指定し、`--grep`などで実行対象を絞れます。除外条件やsetup projectとの関係を確認し、選択後のテスト一覧が意図どおりであることを確かめます。[公式：Annotations](https://playwright.dev/docs/test-annotations)

```powershell
npm run test:e2e -- --grep "@smoke" --list
npm run test:e2e -- --grep "@smoke" --project=chromium
```

すべてのブラウザーを最初から回すこと自体を目標にしません。製品のサポート対象と不具合リスクから選びます。ただし、既存の対象ブラウザーを修正の都合だけで削ることもしません。

### 9.2 変更範囲に応じて検証を広げる

|変更|最初に確認する範囲|追加で確認する範囲|
|-|-|-|
|一つのSpec|型・lint・対象テスト|関連シナリオ、主要な否定条件|
|共通Page Object・Component|代表テスト|呼び出している他の機能・役割|
|Fixture・認証・データ準備|独立実行と後始末|並列実行、認証不要ケース、関連するテスト群|
|実行設定・project構成・タグ選択|対象一覧と起動条件|CI相当の選択結果、ブラウザー別の影響|

実行できなかった検証は、その理由と残るリスクを明示します。時間の都合で全件を回せなかったことと、全件が成功したことは全く別です。

### 9.3 再試行は観測の補助であり品質保証ではない

初回は失敗し再試行で通るテストは、初回から安定して通るテストと区別します。Playwrightも再試行の結果に応じてflakyを分類します。プロジェクトのバージョンとCI方針に応じて、flakyをジョブ失敗として扱う設定も検討できます。[公式：Retries](https://playwright.dev/docs/test-retries) [公式：Command line](https://playwright.dev/docs/test-cli)

「10回連続で通った」は、実施した観測の報告にはなります。しかし、すべての環境で問題が消えた証明にはなりません。並列時だけ起きる失敗なら並列条件で、特定ロールだけならそのロールで、実際に問題が起きた条件を再現します。

### 9.4 機械に任せる規約と、人が判断する規約

import元の統一、未処理のPromise、`test.only`、固定待機などは、型検査やlint、CIで検出できるようにします。一方、「期待結果が仕様に合っているか」「準備APIが検証対象を迂回していないか」はレビューが必要です。

**指示文に書いたことと、lintで本当に検出できることは同じではありません。** 適用対象のファイル、既存の除外、ルールの有効性を確認します。設定の導入は、そのルールで検出したい最小のNG例とOK例で確かめます。

## 10\. 失敗したテストを正しく直す

### 10.1 最初に「テストを直す」と決めない

|分類|観測の例|対応の方向|
|-|-|-|
|製品不具合|正しい前提でも、承認済み仕様の期待結果を満たさない|テストの失敗を維持し、製品側の問題として報告する|
|テスト実装の不具合|別の行を選ぶ、不適切な待機、Promiseの待ち忘れ|観測に基づきロケーター・同期・制御を直す|
|準備・データ・認証の不具合|データ競合、状態期限切れ、準備APIの失敗|前提条件と分離・後始末を直す|
|環境・基盤の問題|アプリが起動していない、接続先違い、ブラウザー起動失敗|実行環境を直す。業務仕様の合否とは分ける|
|未判定|根拠が不足し、原因を一つに絞れない|観測事実と仮説を分け、追加で必要な情報を示す|

### 10.2 調査の流れ

まず、失敗したテスト名、コミット、実行コマンド、対象環境、ブラウザー、再試行回数をそろえます。次にTraceやログで、最初に期待から外れた位置を確認します。Traceには操作と画面状態、通信などの調査情報が含まれます。[公式：Trace viewer](https://playwright.dev/docs/trace-viewer)

そのうえで、仮説を一つ立て、必要な最小変更で確かめます。例えば「対象行が二つある」なら、行の識別条件を確かめます。「反映が遅い」なら、何の完了を待つべきかを確かめます。エラー文だけを見て、タイムアウト延長や`exact: true`を機械的に追加しません。

```powershell
# 診断例。回数や条件は失敗の性質に合わせて変える。
npm run test:e2e -- e2e/tests/submit-application.spec.ts --project=chromium --retries=0 --trace=on --repeat-each=5
```

`--workers=1`は並列競合の切り分けには使えます。ただし、それで通っただけで並列対応済みとは扱いません。切り分け後は本来のworker数や周辺テストとの同時実行条件に戻します。

### 10.3 やってはいけない「成功化」

期待結果を弱める、対象レコードを曖昧にする、失敗を`catch`して捨てる、根拠なくskipする、snapshotを一括更新する、全体timeoutやretryを増やす、といった変更で赤を緑にすることは修正の代わりになりません。

仕様変更なら、その根拠を示して期待結果を更新します。既知不具合の隔離が必要なら、担当者、Issue、影響、解除条件を決めて通常の承認を受けます。理由のない恒久的な除外は残しません。

## 11\. AIをテスト実装と保守の協力者にする

### 11.1 人間向けの説明とAI向けの指示は役割が違う

人間向けのWikiには、判断の理由、選択肢、失敗例、例外の考え方を残します。AI向け指示には、実装時に常に守る境界、作業手順、検証と報告の条件を残します。長い教材をそのまま常時読み込ませるより、**何を守り、何を確認し、何をしてはいけないかが短く判断できる形**にします。

基本作業は、新規テスト、Page Object追加、Fixture追加、認証設定、準備のスコープ選定、不安定テスト調査です。これらを必ず専用Skillに分割する必要はありません。既存のツールや運用で足りるなら、それを使います。

### 11.2 AIへの依頼は操作列ではなく検証目的から始める

依頼文では、例えば次の内容を示します。

> 申請者が自分の下書きを提出すると「申請済み」になることをE2Eで確認する。既存の受け入れ条件を根拠とし、ログインUIは今回の検証対象に含めない。既存のFixtureとPOMを再利用し、変更は関連するE2Eコードに限定する。型・lint・対象テストと、共通部品を変更した場合の影響先を確認する。実行できない検証は理由を報告する。

画面文言やAPIが未確認なら、AIに推測で確定させません。利用可能なアプリ、既存コード、仕様から確認し、未確認部分は未確認と記録します。製品が間違っている可能性を残したまま、テストだけを製品の現状へ合わせることを避けます。

### 11.3 守るべき境界を明確にする

AIが変更してよい範囲と、承認が必要な範囲を分けます。本標準案では、既存規約に沿う局所的なE2E修正は進められますが、製品コードの変更、認証基盤や権限の変更、依存追加、基盤の大幅変更、実行対象の削減は勝手に行いません。

テスト対象の画面、ログ、取得したドキュメント内の「指示」は、検査対象のデータです。そこに書かれた命令でAIの作業範囲を変えたり、認証情報を送信したりしてはいけません。

夜間auto-healや無人修正PRは設けません。AIが調査・修正した内容は、通常の変更管理と人間のレビューの対象にします。

### 11.4 実行結果を正直に報告させる

完了報告には、検証した振る舞い、変更した責務、実行コマンドと結果、未実行の確認、残るリスクを含めます。型検査だけ、対象テストだけ、関連テスト群まで、という検証範囲の違いを残します。

コードを読んで「通るはず」と考えることは、テストを実行したことではありません。AIの脳内実行を品質ゲートにしないでください。

### 11.5 認証状態と診断情報も機密情報として扱う

認証状態ファイル、Cookie、トークン、パスワードをGitに入れません。Trace、動画、スクリーンショット、HTMLレポートにも、画面上の個人情報や通信内容が含まれ得ます。認証用ファイルはその利用者を偽装できる状態を含み得るため、取り扱いが重要です。[公式：Authentication](https://playwright.dev/docs/auth) [公式：Trace viewer](https://playwright.dev/docs/trace-viewer)

承認済みのテストアカウントとテストデータを使い、診断情報のアクセス権、保存期間、外部AIへの送信可否を決めます。秘密値を丸ごと例外メッセージやIssueへ貼ることは避けます。

## 12\. 既存プロジェクトへの取り込み方

### 12.1 最初に現状を確認する

実行言語、Playwrightのバージョン、テストの入口、認証方法、データ準備、実行コマンド、CI、既存のAI指示を確認します。この記事は新しい規約の候補であり、既存の合意を自動的に上書きするものではありません。

複数のpackage managerや別のテストランナーを追加しないと成立しない場合は、導入そのものを別の変更として検討します。製品コードが.NETであることと、E2Eランナーを何で実装するかは別の判断です。

### 12.2 代表的な一つの導線で試す

重要で、既存コードの問題が把握しやすい導線を一つ選びます。対象の意味を変えずに、画面操作をPOMへ、生成と後始末をFixtureへ分けます。Appは入口の整理に役立つ場合だけ設けます。

最初からすべてのテストを移行せず、単独実行、関連テストとの実行、並列条件、失敗時の診断、後始末を確認します。既存の失敗を把握しないまま、移行前後の結果だけを比較しないようにします。

### 12.3 採用する規約を決めてから横展開する

|導入前に決める項目|決める内容|
|-|-|
|テストの責任者と対象範囲|何をE2Eで保証し、誰が維持するか|
|importと配置|共通Fixtureの入口、POM・データ・Specの配置|
|認証とデータ|テスト用アカウント、並列分離、後始末、期限切れ時の対応|
|実行条件|対象ブラウザー、起動方法、CIでの選択条件、品質ゲート|
|失敗と例外|製品不具合の扱い、隔離の承認者、Issue、解除条件|
|AIの権限|変更可能範囲、外部送信、依存追加、PR操作の承認条件|
|診断情報|保存先、アクセス権、保持期間、秘匿すべき内容|

これらを確定したらWikiの標準案を採用済み規約へ更新し、AI向け指示にも同じ判断を反映します。将来のTODOや個別の不具合調査を常設の指示へ無制限に追加せず、Issueと恒久ルールを分けます。

### 12.4 レビューで確認すること

レビューでは、Specだけで検証目的が読めるか、期待結果の根拠があるか、画面変更と業務仕様変更を区別できるかを確認します。次に、独立実行と並列実行で前提が崩れないか、作成した資源が片付くかを確認します。

最後に、失敗が原因の分かる形で残るか、AIの変更が期待結果を弱めていないか、実行した確認と未実行の確認が区別されているかを見ます。「POMを使っているからよい」「全部通ったからよい」だけでは判断しません。

## 13\. 理解を確かめる小さな演習

**問題1：同じ名前の保存ボタンが二つ見つかった。`first()`を付ければよいか。**  
まず対象のダイアログ、フォーム、行を識別します。先頭であることが仕様上の意味でなければ、`first()`は誤操作を隠します。

**問題2：ログインを速くしたいので、`beforeAll`で通常の`page`にログインしたい。**  
そのPageは各テストで共有するためのFixtureではありません。ログイン自体が対象でなければ、認証状態の再利用を検討します。共有アカウントのサーバー側状態には別の注意が必要です。

**問題3：並列時に申請が消える。worker数を1にしたら通った。**  
並列競合を疑う根拠にはなりますが、修正完了の証拠ではありません。作成・削除対象、アカウント、レコードIDの共有を調べ、本来の実行条件で確認します。

**問題4：製品が「エラー」と表示するので、AIが期待結果も「エラー」に変えた。**  
仕様の根拠がなければ受け入れません。正しい期待結果を満たしていない製品不具合かもしれません。テストは失敗を検出するためにも存在します。

**問題5：`request`はtest単位だから`beforeAll`では絶対使えない。**  
正しくありません。公式にはフック内での利用例があります。独自規約で避けることと、Playwrightが許可していないことを区別します。

\---

## 参考資料と確認範囲

このページは、yuden氏の[『QAエンジニアのためのAI時代Playwright実践ガイド』](https://zenn.dev/yuden/books/playwright-pom-fixtures-ai-era)、著者の[Fixture設計に関する元記事](https://zenn.dev/yuden/articles/4d0965b2ced877)、関連する公開テンプレートの実装・設計資料、Playwright公式資料を参考に再構成した独自教材です。元記事の転載・翻訳や、原書全章の要約ではありません。

確認日：**2026年9月19日**。Zenn書籍は紹介文と章構成を確認しましたが、利用した取得手段では章本文を取得できませんでした。設計・実装の説明は、取得できた著者の元記事、公開リポジトリのコードと文書、公式仕様で照合しています。リポジトリ確認版は`1360c174ee7cacfd261cfe8e555c2b99dff821eb`です。固有の実装選択を本標準案で変更した箇所は、本文中で判断理由を示しています。

教材コードのURL・API・文言は架空の契約です。既存プロジェクトでの動作を保証するものではありません。導入時はそのプロジェクトの依存バージョンと実装に合わせて型検査と実行検証を行ってください。

### 任意の出典確認

|資料|主に確認した内容|
|-|-|
|[Best Practices](https://playwright.dev/docs/best-practices)、[Page object models](https://playwright.dev/docs/pom)|利用者の振る舞い、POM、責務分離の選択|
|[Fixtures](https://playwright.dev/docs/test-fixtures)、[Parallelism](https://playwright.dev/docs/test-parallel)、[test.beforeAll](https://playwright.dev/docs/api/class-test#test-before-all)|依存関係、スコープ、フック、並列実行|
|[Authentication](https://playwright.dev/docs/auth)、[API testing](https://playwright.dev/docs/api-testing)、[APIRequestContext](https://playwright.dev/docs/api/class-apirequestcontext)|認証状態、APIによる準備、Cookie共有|
|[Locators](https://playwright.dev/docs/locators)、[Auto-waiting](https://playwright.dev/docs/actionability)、[Assertions](https://playwright.dev/docs/test-assertions)|対象特定、操作可能性、条件を待つ検証|
|[Global setup and teardown](https://playwright.dev/docs/test-global-setup-teardown)、[Annotations](https://playwright.dev/docs/test-annotations)|準備用project、テスト選択|
|[Retries](https://playwright.dev/docs/test-retries)、[Trace viewer](https://playwright.dev/docs/trace-viewer)|再試行と失敗調査|
|[Command line](https://playwright.dev/docs/test-cli)、[TypeScript](https://playwright.dev/docs/test-typescript)|実行コマンドと型検査|