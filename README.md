# while
Unresolved reference: asLiveData while converting Flow to LiveData
52

I have the following situation:

There's my repository class:

import com.mikhailovskii.timesapp.util.Result
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.flow

class LoginRepository {

    fun fetchUser() = flow {
        emit(Result.Loading)
        delay(1000)
        emit(Result.Success((0..20).random()))
    }

}
There's ViewModel class:

import androidx.lifecycle.LiveData
import androidx.lifecycle.ViewModel
import com.mikhailovskii.timesapp.util.Result

class LoginViewModel() : ViewModel() {

    private val loginRepository = LoginRepository()

    private val a = loginRepository.fetchUser()


    val user: LiveData<Result<Int>> get() = loginRepository.fetchUser().asLiveData()

}
And there's Result class:

sealed class Result<out R> {

    data class Success<out T>(val data: T) : Result<T>()

    object Loading : Result<Nothing>()

    object Error : Result<Nothing>()

}
So, when I try to convert the Repository's Flow to the LiveData with the help of asLiveData method, asLiveData is underlined and studio writes that it's an unresolved reference. But I cannot understand why does it happens, as repository returns Flow. So, how what's the problem and how can I solve it?
https://vk.com/topic-234877188_54899742

https://vk.com/topic-234877188_54899721

https://vk.com/topic-234877188_54899711

https://vk.com/topic-234877188_54899699

https://vk.com/topic-234877188_54899686

https://vk.com/topic-234877188_54899670

https://vk.com/topic-234877188_54899655

https://vk.com/topic-234877188_54899633

https://vk.com/topic-234877188_54899620

https://vk.com/topic-234877188_54899610

https://vk.com/topic-234877188_54899601

https://vk.com/topic-234877188_54899581

https://vk.com/topic-234877188_54899570

https://vk.com/topic-234877188_54899550

https://vk.com/topic-234877188_54899537

https://vk.com/topic-234877188_54899520

https://vk.com/topic-234877188_54899511

https://vk.com/topic-234877188_54899499

https://vk.com/topic-234877188_54899487

https://vk.com/topic-234877188_54899456

https://vk.com/topic-234877188_54899442

https://vk.com/topic-234877188_54899428

https://vk.com/topic-234877188_54899413

https://vk.com/topic-234877188_54899402

https://vk.com/topic-234877188_54899386

https://vk.com/topic-234877188_54899362

https://vk.com/topic-234877188_54899347

https://vk.com/topic-234877188_54899337

https://vk.com/topic-234877188_54899323

https://vk.com/topic-234877188_54899300

https://vk.com/topic-234877188_54899289

https://vk.com/topic-234877188_54899262

https://vk.com/topic-234877188_54899246

https://vk.com/topic-234877188_54899231

https://vk.com/topic-234877188_54899214

https://vk.com/topic-234877188_54899197

https://vk.com/topic-234877188_54899177

https://vk.com/topic-234877188_54899148

https://vk.com/topic-234877188_54899133

https://vk.com/topic-234877188_54899114

https://vk.com/topic-234877188_54899094

https://vk.com/topic-234877188_54899077

https://vk.com/topic-234877188_54899052

https://vk.com/topic-234877188_54899028

https://vk.com/topic-234877188_54899015

https://vk.com/topic-234877188_54898994

https://vk.com/topic-234877188_54898975

https://vk.com/topic-234877188_54898955

https://vk.com/topic-234877188_54898895

https://vk.com/topic-234877188_54898877

https://vk.com/topic-234877188_54898862

https://vk.com/topic-234877188_54898845

https://vk.com/topic-234877188_54898824

https://vk.com/topic-234877188_54898818

https://vk.com/topic-234877188_54898782

https://vk.com/topic-234877188_54898766

https://vk.com/topic-234877188_54898751

https://vk.com/topic-234877188_54898735

https://vk.com/topic-234877188_54898723

https://vk.com/topic-234877188_54898711

https://vk.com/topic-234877188_54898687

https://vk.com/topic-234877188_54898679

https://vk.com/topic-234877188_54898667

https://vk.com/topic-234877188_54898654

https://vk.com/topic-234877188_54898646

https://vk.com/topic-234877188_54898632

https://vk.com/topic-234877188_54898610

https://vk.com/topic-234877188_54898593

https://vk.com/topic-234877188_54898582

https://vk.com/topic-234877188_54898566

https://vk.com/topic-234877188_54898555

https://vk.com/topic-234873726_54758071

https://vk.com/topic-234873726_54758055

https://vk.com/topic-234873726_54758043

https://vk.com/topic-234873726_54758033

https://vk.com/topic-234873726_54758013

https://vk.com/topic-234873726_54757999

https://vk.com/topic-234873726_54757985

https://vk.com/topic-234873726_54757970

https://vk.com/topic-234873726_54757957

https://vk.com/topic-234873726_54757941

https://vk.com/topic-234873726_54757917

https://vk.com/topic-234873726_54757907

https://vk.com/topic-234873726_54757889

https://vk.com/topic-234873726_54757868

https://vk.com/topic-234873726_54757856

https://vk.com/topic-234873726_54757843

https://vk.com/topic-234873726_54757821

https://vk.com/topic-234873726_54757805

https://vk.com/topic-234873726_54757782

https://vk.com/topic-234873726_54757773

https://vk.com/topic-234873726_54757759

https://vk.com/topic-234873726_54757744

https://vk.com/topic-234873726_54757725

https://vk.com/topic-234873726_54757711

https://vk.com/topic-234873726_54757698

https://vk.com/topic-234873726_54757682

https://vk.com/topic-234873726_54757670

https://vk.com/topic-234873726_54757659

https://vk.com/topic-234873726_54757627

https://vk.com/topic-234873726_54757614

https://vk.com/topic-234873726_54757598

https://vk.com/topic-234873726_54757583

https://vk.com/topic-234873726_54757569

https://vk.com/topic-234873726_54757555

https://vk.com/topic-234873726_54757532

https://vk.com/topic-234873726_54757517

https://vk.com/topic-234873726_54757499

https://vk.com/topic-234873726_54757490

https://vk.com/topic-234873726_54757476

https://vk.com/topic-234873726_54757462

https://vk.com/topic-234873726_54757433

https://vk.com/topic-234873726_54757421

https://vk.com/topic-234873726_54757406

https://vk.com/topic-234873726_54757387

https://vk.com/topic-234873726_54757367

https://vk.com/topic-234873726_54757351

https://vk.com/topic-234873726_54757321

https://vk.com/topic-234873726_54757300

https://vk.com/topic-234873726_54757282

https://vk.com/topic-234873726_54757259

https://vk.com/topic-234873726_54757243

https://vk.com/topic-234873726_54757215

https://vk.com/topic-234873726_54757187

https://vk.com/topic-234873726_54757163

https://vk.com/topic-234873726_54757144

https://vk.com/topic-234873726_54757119

https://vk.com/topic-234873726_54757093

https://vk.com/topic-234873726_54757070

https://vk.com/topic-234873726_54757039

https://vk.com/topic-234873726_54757018

https://vk.com/topic-234873726_54757002

https://vk.com/topic-234873726_54756973

https://vk.com/topic-234873726_54756956

https://vk.com/topic-234873726_54756936

https://vk.com/topic-234873726_54756896

https://vk.com/topic-234873726_54756884

https://vk.com/topic-234873726_54756856

https://vk.com/topic-234873726_54756835

https://vk.com/topic-234873726_54756817

https://vk.com/topic-234873726_54756795

https://vk.com/topic-234873726_54756762

https://vk.com/topic-234873726_54756744

https://vk.com/topic-234873726_54756717

https://vk.com/topic-234873726_54756698

https://vk.com/topic-234873726_54756681

https://vk.com/topic-234873726_54756663

https://vk.com/topic-234873726_54756626

https://vk.com/topic-234873726_54756609

https://vk.com/topic-234873726_54756590

https://vk.com/topic-234873726_54756568

https://vk.com/topic-234873726_54756544

https://vk.com/topic-234873726_54756530

https://vk.com/topic-234873726_54756498

https://vk.com/topic-234873726_54756477

https://vk.com/topic-234873726_54756456

https://vk.com/topic-234873726_54756439

https://vk.com/topic-234873726_54756410

https://vk.com/topic-234873726_54756393

https://vk.com/topic-234873726_54756358

https://vk.com/topic-234873726_54756341

https://vk.com/topic-234873726_54756320

https://vk.com/topic-234873726_54756293

https://vk.com/topic-234873726_54756275

https://vk.com/topic-234873726_54756251

https://vk.com/topic-234873726_54756217

https://vk.com/topic-234873726_54756195

https://vk.com/topic-234873726_54756173

https://vk.com/topic-234873726_54756152

https://vk.com/topic-234873726_54756132

https://vk.com/topic-234873726_54756110

https://vk.com/topic-234873726_54756077

https://vk.com/topic-234873726_54756058

https://vk.com/topic-234873726_54756035

https://vk.com/topic-234873726_54756010

https://vk.com/topic-234873726_54755988

https://vk.com/topic-234873726_54755962

https://vk.com/topic-234873726_54755928

https://vk.com/topic-234873726_54755909

https://vk.com/topic-234873726_54755886

https://vk.com/topic-234873726_54755854

https://vk.com/topic-234873726_54755832

https://vk.com/topic-234873726_54755810

https://vk.com/topic-234873726_54755774

https://vk.com/topic-234873726_54755748

https://vk.com/topic-234873726_54755722

https://vk.com/topic-234873726_54755696

https://vk.com/topic-234873726_54755671

https://vk.com/topic-234873726_54755641

https://vk.com/topic-234873726_54755603

https://vk.com/topic-234873726_54755581

https://vk.com/topic-234873726_54755548

https://vk.com/topic-234873726_54755522

https://vk.com/topic-234873726_54755492

https://vk.com/topic-234873726_54755474

https://vk.com/topic-234873726_54755434

https://vk.com/topic-234873726_54755409

https://vk.com/topic-234873726_54755386

https://vk.com/topic-234873726_54755363

https://vk.com/topic-234873726_54755338

https://vk.com/topic-234873726_54755319

https://vk.com/topic-234873726_54755279

https://vk.com/topic-234873726_54755247

https://vk.com/topic-234873726_54755229

https://vk.com/topic-234873726_54755203

https://vk.com/topic-234873726_54755174

https://vk.com/topic-234873726_54755159

https://vk.com/topic-234873726_54755114

https://vk.com/topic-234873726_54755091

https://vk.com/topic-234873726_54755066

https://vk.com/topic-234873726_54755036

https://vk.com/topic-234873726_54755009

https://vk.com/topic-234873726_54754982

https://vk.com/topic-234873726_54754946

https://vk.com/topic-234873726_54754912

https://vk.com/topic-234873726_54754887

https://vk.com/topic-234873726_54754857

https://vk.com/topic-234873726_54754836

