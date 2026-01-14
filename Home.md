# Sažetak
Laravel Tasks je mini task manager aplikacija napravljena u Laravelu (Blade + Breeze auth). Aplikacija omogućava registraciju i prijavu korisnika, kreiranje i upravljanje taskovima, te osigurava da korisnik može upravljati samo svojim taskovima (Policy/Authorization). Ugrađeni su filteri, pretraga, sortiranje, paginacija, seed demo podaci i Feature testovi.

# Glavne funkcionalnosti
* Autentikacija: registracija, login, logout (Laravel Breeze)
*  Tasks CRUD: create, list, edit, delete
*  Ownership security:
   * Task pripada useru preko tasks.user_id
   *  TaskPolicy + @can u Blade-u
   *  korisnik ne može edit/delete/toggle tuđe taskove
*  Toggle done/undo direktno iz liste

# Filteri i UX:
  *  filter po prioritetu (low, medium, high)
  * filter po statusu (active, done)
  * search po title-u (q)
  * sort (npr. newest/oldest/priority/done-first)
  * pagination
  * “chips” prikaz aktivnih filtera + uklanjanje pojedinog filtera
  * highlight search match u title-u
  * flash poruke nakon akcija

# Seed demo podaci:
demo user + seed taskovi

# Testovi:
feature testovi za create, auth zaštitu, ownership (403), filtere i toggle

# Tehnički stack
* PHP 8.3+
* Laravel
* Blade + Tailwind (Breeze)
* SQLite (local dev)
* Vite (frontend build)
* PHPUnit (feature tests)

# Struktura projekta (važni dijelovi)

## Modeli
### App\Models\Task
* Sadrži fillable polja (primjer): title, description, priority, is_done, user_id
* Relacija na korisnika:
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

## Migracije
### create_tasks_table
Tasks tablica sadrži user_id kao NOT NULL i foreign key: $table->foreignId('user_id')->constrained()->cascadeOnDelete();

To osigurava:
* svaki task mora imati ownera
* brisanjem usera brišu se njegovi taskovi

## Controllers
### TaskController
* Osnovne metode:
   * index() – listanje taskova s filterima, search, sort, pagination
   * create() – forma za novi task
   * store() – spremanje novog taska (Form Request validacija)
   * edit(Task $task) – forma za uređivanje
   * update(UpdateTaskRequest $request, Task $task) – update (validacija + authorize)
   * destroy(Task $task) – brisanje (authorize)
   * toggleDone(Task $task) – done/undo (authorize)
Napomena: index() dohvaća samo taskove ulogiranog usera: $query = Task::where('user_id', auth()->id());

## Form Requests (validacija)
Koriste se:
* StoreTaskRequest
* UpdateTaskRequest

> Primjer ruleova:
public function rules(): array
{
    return [
        'title' => 'required|string|min:3|max:255',
        'description' => 'nullable|string|max:2000',
        'priority' => 'required|in:low,medium,high',
        'is_done' => 'sometimes|boolean',
    ];
}
* Važno: authorize() mora vraćati true (ili auth()->check()), inače baca 403.

## Authorization (Policy)
### TaskPolicy
* Glavni cilj: korisnik može upravljati samo taskovima gdje je task.user_id === auth()->id().
>  Primjer: 
> public function update(User $user, Task $task): bool
> {
    > return $task->user_id === $user->id;
> }
* Policy se registrira u AuthServiceProvider.

### U TaskController se koristi: 
> $this->authorize('update', $task);

### U Blade-u se koristi: 
> @can('update', $task)  ... @endcan

## Views
### resources/views/tasks/ (tipično):
* index.blade.php – lista + filteri + paginacija
* create.blade.php – forma za novi task
* edit.blade.php – forma za uređivanje

### UI dijelovi:
* filter forma (GET) sa priority, status, sort, q
* “chips” prikaz aktivnih filtera
* highlight match (mark) u title-u

## Blade komponenta: Form errors
Komponenta resources/views/components/form-errors.blade.php prikazuje validacijske greške

## Testovi
Nalaze se u: tests/Feature/TaskTest.php
Testiraju:
  * ulogirani user može kreirati task
  * guest ne može kreirati task (redirect na login)
  * user ne može edit/delete tuđi task (403)
  * filteri rade (priority/status)
  * toggle done radi
> Pokretanje svih testova: php artisan test
